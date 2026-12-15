# Track 3: Zero-Allocation Systems, SIMD & Bare-Metal GPU

![Track 3: Zero-Alloc & GPU Systems](assets/track03_gpu.jpg)

**Estimated Time:** 6 hours (`4` modules + `2` interactive labs)

Track 3 covers the systems-engineering layer of the Glacier stack: eliminating Gen0/Gen2 GC pressure with `Span<T>` and `ArrayPool<T>`, writing tail-safe `Vector512<T>` / `Vector256<T>` SIMD loops, running reverse-mode autograd and `Q8_0`/`Q4_K` quantization in pure C#, and orchestrating bare-metal GPU kernels and multi-node LLM splits over 1GbE LAN.

## Prerequisites & Hardware Notes

- Working C# familiarity (`Span<T>`, `Memory<T>`, `IDisposable`, and `using` scopes)
- `.NET 10` SDK on Windows 11 or Linux (x64 `AVX-512` / `AVX2` or ARM64 `AdvSimd`)
- Discrete GPU optional — CPU SIMD fallback executes every module locally, while `Glacier.Gpu` (`2.0.0`) and `Glacier.Inference` auto-detect installed CUDA, Direct3D 12, Vulkan 1.3, or AMD ROCm/HIP COv5 drivers
- BenchmarkDotNet and xUnit basics for `-c Release` microbenchmarks and steady-state allocation probes

## What You Will Build & Verify

- Synchronous single-thread `GC.GetAllocatedBytesForCurrentThread()` steady-state guards proving `0 B` managed heap growth across `DescriptiveStats` and `Fft.Forward`
- Hardware-width SIMD dispatchers (`Vector512<T>` -> `Vector256<T>` -> `Vector128<T>`) paired with xUnit parity suites across ragged tail lengths (`0, 1, 3, 7, 17, 4096`)
- Scoped `AutogradTape` training loops, `HadamardTransform` + `Q8_0`/`Q4_K` quantization round-trips, and GGUF LoRA merges
- Multi-tier `DeviceMemoryPool` arena bindings, `PagedBlockPool` KV management, and `27:21` heterogeneous cluster splits over `64 B` framed `INT8` activations

---

## Course Architecture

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
    M1["Module 1\nSpan&lt;T&gt; &amp; 0 B Probes"] --> M2["Module 2\nVector512/256 &amp; Tail Loops"]
    M2 --> M3["Module 3\nTensor, Quant &amp; LoRA"]
    M3 --> M4["Module 4\nGPU, Inference &amp; Cluster"]
    M3 -.-> L6["Lab 06 (.glnb)"]
    M4 -.-> L8["Lab 08 (.glnb)"]

    style M1 fill:#181a20,stroke:#06b6d4,color:#e5e7eb
    style M2 fill:#181a20,stroke:#06b6d4,color:#e5e7eb
    style M3 fill:#1e2028,stroke:#8b5cf6,color:#e5e7eb
    style M4 fill:#1e2028,stroke:#8b5cf6,color:#e5e7eb
    style L6 fill:#131419,stroke:#0891b2,color:#e5e7eb
    style L8 fill:#131419,stroke:#0891b2,color:#e5e7eb
```

---

## Modules

| Module | Topic | Packages & Demos Covered | Interactive Lab |
| :--- | :--- | :--- | :--- |
| **[Module 1: `Span<T>` Arenas & Steady-State `0 B` Hot Paths](track-03/module-01.md)** | Caller-owned spans, `stackalloc`, `ArrayPool<T>.Shared`, post-JIT `GC.GetAllocatedBytesForCurrentThread()` probes | `Glacier.Sci`, `Glacier.Vision` (`2.0.0`), `Glacier.Sci.Demo` | — |
| **[Module 2: `Vector512<T>` / `Vector256<T>` SIMD Kernels & Tail Parity](track-03/module-02.md)** | `SimdOps.cs` dispatch, `ColorConverter.cs` cascading narrowing, scalar tail tests (`n = 0, 1, 3, 7, 17, 4096`) | `Glacier.Sci`, `Glacier.Vision` (`2.0.0`) | — |
| **[Module 3: Reverse-Mode Autograd, FlashAttention, AMP & Quantization](track-03/module-03.md)** | `AutogradTape`, `FlashAttentionKernels`, `Half`/`BFloat16` GEMM, `CheckpointScope`, `Data` AMP/FSDP, `Onnx 2.0`, `Q8_0`/`Q4_K`, LoRA | `Glacier.Tensor` (`2.0.0`), `Glacier.Data` (`2.0.0`), `Glacier.Onnx` (`2.0.0`), `Glacier.Quant`, `Glacier.Tune` | [`Lab 06`](labs/06_tensor_and_simd_gpu_lab.glnb) |
| **[Module 4: PagedAttention Serving, Unified GPU Fabric & Clusters](track-03/module-04.md)** | `GpuBuffer<T>` (`CUDA`/`HIP COv5`/`Vulkan`/`D3D12`), `DeviceSync`, `HsacoBundle`, `Glacier.Compute`, `PagedBlockPool`, `27:21` split & `64 B` wire framing | `Glacier.Gpu` (`2.0.0`), `Glacier.Compute`, `Glacier.Inference`, `Glacier.Cluster` | [`Lab 08`](labs/08_inference_and_serve_lab.glnb) |

---

## Module Checkpoints

| Module | Verification Target | Passing Signal |
| :--- | :--- | :--- |
| **Module 1** | `Glacier.Sci.Demo` & synchronous `GC.GetAllocatedBytesForCurrentThread()` | `Steady-state Stats + Radix-2 FFT alloc: 0 B` |
| **Module 2** | `Glacier.Sci.Tests` & `Glacier.Vision.Tests` tail suites (`n = 0, 1, 3, 7, 17, 4096`) | `< 1e-12` FP64 sum parity; bit-exact BT.601 integer shifts |
| **Module 3** | `Glacier.Quant.Demo` & `labs/06_tensor_and_simd_gpu_lab.glnb` | Decreasing MSE loss; `Q8_0` (`0.999996`) & `Q4_K` (`0.999741`) cosine parity |
| **Module 4** | `Glacier.Inference.Demo` & `labs/08_inference_and_serve_lab.glnb` | `7` blocks allocated for `100` tokens; `256/256` freed on `ReleaseAll()` |

---

## Quick Verification Commands

Verify the offline demos supporting Modules 1, 3, and 4 directly from the workspace root (`-p:NuGetAudit=false` avoids online NuGet advisory checks in air-gapped environments):

```powershell
dotnet run -c Release -p:NuGetAudit=false --project Glacier.Sci/samples/Glacier.Sci.Demo/Glacier.Sci.Demo.csproj
dotnet run -c Release -p:NuGetAudit=false --project Glacier.Tensor/samples/Glacier.Tensor.Demo/Glacier.Tensor.Demo.csproj
dotnet run -c Release -p:NuGetAudit=false --project Glacier.Data/samples/Glacier.Data.Demo/Glacier.Data.Demo.csproj
dotnet run -c Release -p:NuGetAudit=false --project Glacier.Quant/samples/Glacier.Quant.Demo/Glacier.Quant.Demo.csproj
dotnet run -c Release -p:NuGetAudit=false --project Glacier.Gpu/samples/Glacier.Gpu.Demo/Glacier.Gpu.Demo.csproj
dotnet run -c Release -p:NuGetAudit=false --project Glacier.Inference/samples/Glacier.Inference.Demo/Glacier.Inference.Demo.csproj
```

When finished with Module 4, explore [Use Case 04: Distributed Consumer-GPU LLM Cluster](../use-cases/04_distributed_llm_cluster.md) or continue to [Track 4: Glacier UIs, Testing & Security](track_04_glacier_uis_testing.md).
