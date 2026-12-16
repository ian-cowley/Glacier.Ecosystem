[Training Hub](../README.md) / [Track 3: Zero-Alloc & GPU Systems](../track_03_zero_alloc_gpu.md) / **Module 4**

# Module 4: PagedAttention Serving, Unified GPU Fabric & Distributed Clusters

**Estimated Time:** 90 minutes | **Packages:** [`Glacier.Gpu`](https://github.com/ian-cowley/Glacier.Gpu) (`v2.0.0`), [`Glacier.Compute`](https://github.com/ian-cowley/Glacier.Compute), [`Glacier.Inference`](https://github.com/ian-cowley/Glacier.Inference), [`Glacier.Cluster`](https://github.com/ian-cowley/Glacier.Cluster) | **Lab:** [`08_inference_and_serve_lab.glnb`](../labs/08_inference_and_serve_lab.glnb)

---

## Why This Matters

Once a model outgrows a single `8 GB` consumer GPU or needs custom fused shaders without a `5 GB` CUDA Toolkit install, managed runtime code has to talk directly to OS drivers and pack multi-node activations tightly over the wire—and fail loudly instead of silently pretending a CPU thread is an NVIDIA GPU when hardware is missing.

Glacier combines bare-metal driver bindings (`Glacier.Gpu 2.0.0`), in-memory SSA shader emission and arena sub-allocation (`Glacier.Compute`), paged KV pooling and local execution (`Glacier.Inference` / `Glacier.Serve`), and heterogeneous pipeline splitting (`Glacier.Cluster`) inside one AOT-compatible address space.

---

## Mental Model & Architecture

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {
  'background': '#0f1014',
  'primaryColor': '#181a20',
  'primaryTextColor': '#e5e7eb',
  'primaryBorderColor': '#06b6d4',
  'lineColor': '#8b93a3',
  'secondaryColor': '#131419',
  'tertiaryColor': '#1e2028',
  'fontFamily': 'Inter, Segoe UI, sans-serif'
}}}%%
flowchart LR
    Compute["Glacier.Compute\nGraphCompiler + StaticMemoryPlanner"] -->|"PTX / SPIR-V / MSL / HIP\n+ ArenaLease"| Gpu["Glacier.Gpu 2.0.0\nGpuBuffer<T> + DeviceSync + HsacoBundle"]
    Gpu -->|"Stage 0 (Layers 0..26, 27L)\nRTX 4060 8 GB"| Inf["Glacier.Inference\n2.82 GB Free VRAM Headroom"]
    Inf -->|"64B Header + 5,124B INT8\n(Dim 5120 over LAN)"| Cluster["Glacier.Cluster\nSystem.IO.Pipelines + PQC"]
    Cluster -->|"Stage 1 (Layers 27..47, 21L)\nRTX 3060 12 GB"| Worker["Glacier.Cluster + Inference\nLogits + Argmax Sampler"]

    style Compute fill:#131419,stroke:#0891b2,color:#e5e7eb
    style Gpu fill:#181a20,stroke:#06b6d4,color:#e5e7eb
    style Inf fill:#1e2028,stroke:#8b5cf6,color:#e5e7eb
    style Cluster fill:#181a20,stroke:#06b6d4,color:#e5e7eb
    style Worker fill:#1e2028,stroke:#8b5cf6,color:#e5e7eb
```

---

## Guided Walkthrough

### 1. Probing Hardware & Compiling Shaders Without External SDKs

`Glacier.Gpu 2.0.0` loads `nvcuda.dll` / `libcuda.so.1`, `d3d12.dll`, `vulkan-1.dll` / `libvulkan.so.1`, or `amdhip64*.dll` directly via `[LibraryImport]` and `delegate* unmanaged` pointers, providing unified `GpuBuffer<T>` (`GpuBackendKind`: `Cuda`, `Hip`, `Vulkan`, `D3D12`, `Metal`, `HostMapped`), `DeviceSync`, `PinnedHostBuffer<T>`, `GpuBufferPool<T>`, `HsacoBundle` multi-arch Code Object V5 parsing/validation (`gfx1100`/`gfx1150`/`gfx1200`/`gfx90a`/`gfx942`), `D3D12TransferContext`, and `HOST_CACHED` Vulkan staging (`668x` faster `16 MB` downloads on RTX 4060, `105x` on Radeon 890M). In Release `Benchmark 8` (`16 MB` transfers), `GpuBuffer<float>` delivers `248.77 GB/s` CUDA DtoD, `39.06 / 14.61 GB/s` Vulkan HtoD/DtoH, `14.98 / 16.73 GB/s` AMD HIP, and `6.34 / 5.77 GB/s` D3D12, while `CudaGraphExecutor` replays 16 kernels in `31.62 us` (`5.51x`) and `PersistentRingBuffer` enqueues tasks in `1.118 us` (`9.4x` vs `cuLaunchKernel`).

Meanwhile `Glacier.Compute` lowers SSA graphs into PTX 8.0, SPIR-V 1.6, Metal 3.1 MSL, and Wave32/Wave64 AMD HIP C++ in memory and packs non-aliasing offsets via `StaticMemoryPlanner`:

```csharp
var builder = new IrGraphBuilder("transformer_mlp");
IrValue x = builder.Input("x", IrShape.Matrix(4, 8));
IrValue w = builder.Input("w", IrShape.Matrix(8, 8));
IrValue bias = builder.Input("bias", IrShape.Vector(8));
IrGraph graph = builder.Build(builder.Add(builder.LayerNorm(builder.Gelu(builder.Add(builder.MatMul(x, w), bias))), x));

CompiledGraphPlan plan = GraphCompiler.Compile(graph);
using var pool = new DeviceMemoryPool(buddyArenaBytes: 16 * 1024 * 1024);
using ArenaLease arena = plan.MemoryPlan.BindArena(pool);
```

And in `Glacier.Gpu 2.0.0`, `GpuEngineFactory.CreateOptimalEngine()` + `GpuBuffer<T>` + `DeviceSync` probe CUDA, AMD HIP, D3D12, and Vulkan, throwing `PlatformNotSupportedException` honestly when no bare-metal GPU is present (or returning `null` from `TryCreateVulkanEngine()` / `TryCreateD3D12Engine()`):

```csharp
using Glacier.Gpu.Common;
using Glacier.Gpu.Engines;
using Glacier.Gpu.Factory;

try
{
    using IGpuEngine gpuEngine = GpuEngineFactory.CreateOptimalEngine();
    GpuMemoryCapabilities caps = GpuMemoryCapabilities.FromEngine(gpuEngine);
    Console.WriteLine($"Engine={gpuEngine.DeviceInfo.DeviceName}, ZeroCopyHost={caps.HasZeroCopyHostAccess}");

    using var host = PinnedHostBuffer<float>.AllocateOptimal(gpuEngine, 1024);
    host.Span.Fill(1.0f);
    using var gpuBuf = GpuBuffer<float>.Allocate(gpuEngine, host.ReadOnlySpan);
    DeviceSync.WaitForBuffer(gpuBuf);
}
catch (PlatformNotSupportedException ex)
{
    Console.WriteLine($"No bare-metal GPU detected (honest hardware gate): {ex.Message}");
}
```

Run the GPU discovery and offline `Glacier.Inference` probe demos:

```powershell
dotnet run -c Release -p:NuGetAudit=false --project Glacier.Gpu/samples/Glacier.Gpu.Demo/Glacier.Gpu.Demo.csproj
dotnet run -c Release -p:NuGetAudit=false --project Glacier.Inference/samples/Glacier.Inference.Demo/Glacier.Inference.Demo.csproj
```

Observed `Glacier.Inference.Demo` probe output on a hybrid laptop:

```text
CPU: AMD Ryzen AI 9 HX 370 w/ Radeon 890M (24 Threads, AVX-512) (24 threads, SIMD: AVX-512)
Host RAM: 15.9 / 31.0 GiB free
Active Device: NVIDIA GeForce RTX 4060 Laptop GPU (BareMetal)
  [0] NVIDIA GeForce RTX 4060 Laptop GPU | Vendor=Nvidia | NPU=False | VRAM=7.77 GiB | Recommended=BareMetal
  [1] AMD Radeon(TM) 890M Graphics | Vendor=Amd | NPU=False | VRAM=0.33 GiB | Recommended=BareMetal
  [2] AMD XDNA 2 NPU (Ryzen AI 50 TOPS) | Vendor=Amd | NPU=True | VRAM=0.00 GiB | Recommended=NpuSidecar
  [3] AMD Ryzen AI 9 HX 370 w/ Radeon 890M (24 Threads, AVX-512) | Vendor=Cpu | NPU=False | VRAM=0.00 GiB | Recommended=Cpu
```

### 2. PagedAttention KV Pooling & Model Registry (`Glacier.Serve`)

Before distributing across machines, single-node serving prevents KV cache fragmentation with `PagedBlockPool` and `BlockTable` (`Glacier.Serve.Inference.PagedAttention`) and warms up predictors inside `ModelRegistry` (`Glacier.Serve.Models`):

```csharp
using Glacier.Inference.Diagnostics;
using Glacier.Inference.Sampling;
using Glacier.Serve.Inference.PagedAttention;

GlacierDiagnostics.Logger = new ConsoleGlacierLogger();
var sampling = new SamplingOptions { Temperature = 0.7f, TopP = 0.9f, TopK = 40, MaxTokens = 128 };

using var kvPool = new PagedBlockPool(totalBlocks: 256, layers: 28, headsKv: 4, headDim: 128, blockSize: 16);
var table = new BlockTable(kvPool);
for (int tok = 0; tok < 100; tok++)
{
    table.AppendToken(out _, out _);
}

Console.WriteLine($"Allocated blocks for 100 tokens: {table.BlockCount}, Free: {kvPool.FreeBlocksCount}/{kvPool.TotalBlocks}");
table.ReleaseAll();
Console.WriteLine($"After eviction, free pool blocks: {kvPool.FreeBlocksCount}/{kvPool.TotalBlocks}");
```

Notice how `100` tokens across `16`-token pages claim `7` blocks (`249/256` free) and `ReleaseAll()` returns every block to `kvPool` immediately with zero GC fragmentation.

### 3. Before vs. After: Heterogeneous Pipeline Split (`27:21`) & `64B` Framing

Look at the measured optimization of `DeepSeek-R1-Distill-Qwen-14B-Q4_K_M` (`48` layers, `Dim = 5,120`, `Vocab = 152,064`) across an `8 GB` RTX 4060 Laptop (Stage 0) and a `12 GB` RTX 3060 Desktop (Stage 1) over 1GbE LAN (`DEC_HETEROGENEOUS_INFERENCE_REPORT.md`):

- **Before (`28:20` split, uncompressed FP32 wire frames, sequential decode):** `8.48 tok/s` prefill, `2.70 ms` LAN transit, and `20.5 KB` (`20,480 B`) per token over the wire.
- **After (`27:21` Pareto split, fused `64B` headers + per-token `INT8` compression, speculative overlap):**
  - **64-byte aligned socket frame:** `ClusterFrameHeader` (`32 B` `GCLU` header) + `FusedActivationHeader` (`32 B`) + contiguous `INT8` payload (`5,124 B` at `Dim = 5120`, `75%` wire savings vs `20.5 KB`), transported over `PinnedSocketBufferPool` / `System.IO.Pipelines`.
  - **Fail-closed PQC cluster sockets (`Glacier.Cluster`):** Setting `ClusterSecret` plus `RequireEncryptedTransport = true` on `ClusterCoordinatorOptions` and `ClusterWorkerOptions` negotiates an ephemeral `ML-KEM-1024 + HQC-256` handshake (`5.412 ms` TCP loopback) and encrypts frames via `AES-256-GCM` (`589.4 MiB/s` TCP loopback).
  - **Optimal `27:21` layer split:** `ClusterResourcePlanner` and `HeterogeneousLoadBalancer` place Layers `0..26` on RTX 4060 (`2.82 GB` free VRAM headroom preserved) and Layers `27..47` + LM Head on RTX 3060, balancing compute within `Delta T = 1.56 ms` and reaching **`52.46 tok/s`** prefill (`6.19x`), **`23.24 tok/s`** speculative decode (`1.25x`), and **`0.013 ms` loopback / `0.45 ms` LAN transit** with `0` GC collections across `256` continuous steps.

```csharp
using System.Net;
using Glacier.Cluster.Coordinator;

string secret = Environment.GetEnvironmentVariable("GLACIER_CLUSTER_SECRET") ?? string.Empty;
await using var coordinator = new ClusterCoordinator(new ClusterCoordinatorOptions
{
    BindAddress = IPAddress.Loopback,
    Port = 51000,
    ClusterSecret = secret,
    RequireEncryptedTransport = !string.IsNullOrEmpty(secret)
});
await coordinator.StartAsync();
```

---

## Common Pitfalls & Debugging

1. **Ignoring Windows Display Driver Watchdog (TDR) on `IsDisplayDevice` GPUs:** Single compute dispatches exceeding `~2 s` trigger `DXGI_ERROR_DEVICE_RESET`. Cooperative D3D12 prefill chunks prompts into bounded 32-token micro-batches, and `DeviceManager` steers heavy un-preempted passes away from display-attached GPUs unless forced.
2. **Sending unquantized `FP32` activations over 1GbE LAN:** At `Dim = 5120`, `FP32` sends `20.5 KB` per token per step; switching to per-token symmetric `INT8` (`5,124 B` with scale) cuts wire payloads by `75%` while keeping cosine similarity `> 0.9995`.
3. **Leaving `RequireEncryptedTransport = false` on untrusted LANs:** When `ClusterSecret` is set, enable `RequireEncryptedTransport = true` on `ClusterCoordinatorOptions` and `ClusterWorkerOptions` so unencrypted sockets fail closed with `UnauthorizedAccessException`.
4. **Calling `ShaderBytecodeBuilder.BuildDxil` at runtime:** Direct IR-to-DXIL emission throws `NotSupportedException` because retail Direct3D 12 drivers enforce cryptographic `dxil.dll` signing (`DxbcContainerBuilder` wraps precompiled DXC output).

---

## Hands-On Exercise

Open [`labs/08_inference_and_serve_lab.glnb`](../labs/08_inference_and_serve_lab.glnb) and inspect how `PagedBlockPool(totalBlocks: 256, layers: 28, headsKv: 4, headDim: 128, blockSize: 16)` manages `16`-token pages for a `100`-token prompt, then verify why `BlockCount == 7` (`ceil(100 / 16)`) and all `256` blocks return on `ReleaseAll()`. Next, compute the exact payload size in bytes for a `Dim = 4096` per-token symmetric `INT8` activation frame (`1` `float` scale + `4096` `sbyte` elements) paired with a `64 B` fused `ClusterFrameHeader + FusedActivationHeader`.

<details>
<summary>Worked Solution</summary>

1. **`PagedBlockPool` math (`blockSize = 16`, `100` tokens):** `6 * 16 = 96 < 100 <= 7 * 16 = 112`, so `table.AppendToken` allocates **`7` blocks**, leaving `249 / 256` free until `table.ReleaseAll()` restores `256 / 256`.
2. **Wire frame size for `Dim = 4096` (`INT8` + 1 FP32 scale + 64B header):**
   - Payload: `4096 * 1 byte + 4 bytes (FP32 scale) = 4,100 bytes`.
   - Total framed wire packet: `64 bytes (32B ClusterFrameHeader + 32B FusedActivationHeader) + 4,100 bytes = 4,164 bytes` (versus `64 + 4096 * 4 = 16,448 bytes` in `FP32`, a `74.7%` total packet reduction).

</details>

---

## Self-Check

1. Why did shifting from `28:20` to `27:21` layers matter between the `8 GB` RTX 4060 Laptop and `12 GB` RTX 3060 Desktop?
<details>
<summary>Answer</summary>
It balanced stage compute within `1.56 ms` while preserving `2.82 GB` of free dedicated VRAM headroom on the `8 GB` RTX 4060 host (avoiding WDDM VRAM pressure and host spill).
</details>

2. What are the two 32-byte headers that make up the 64-byte aligned distributed activation frame?
<details>
<summary>Answer</summary>
`ClusterFrameHeader` (`32 B` `GCLU` wire framing) followed immediately by `FusedActivationHeader` (`32 B`) ahead of the contiguous activation payload.
</details>

3. Which `Glacier.Inference` helper detects CPU SIMD tiers (`AVX-512`, `AVX2`, `ARM-NEON`), physical RAM, and GPU/NPU adapters offline?
<details>
<summary>Answer</summary>
`HardwareRuntimeProfiler.CaptureSnapshot()` paired with `DeviceManager.GetDevices()`.
</details>

---

**Previous:** [Module 3: Autograd, Quantization & LoRA](module-03.md) | **Track:** [Track 3: Zero-Alloc & GPU Systems](../track_03_zero_alloc_gpu.md) | **Next:** [Use Case 04: Distributed LLM Cluster](../../use-cases/04_distributed_llm_cluster.md)
