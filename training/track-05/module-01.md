[Training Hub](../README.md) / [Track 5: v2.0.0 Edge AI, Native UI & Graphics](../track_05_v2_edge_ui_graphics.md) / **Module 1**

# Module 1: `Glacier.Onnx 2.0` — Opset 21–23, `ExecutionWorkspace` & `Glacier.Onnx.Gpu`

**Estimated Time:** 75 minutes | **Packages:** [`Glacier.Onnx`](https://github.com/ian-cowley/Glacier.Onnx) (`v2.0.0`), `Glacier.Onnx.Gpu` (`v2.0.0`) | **Companion Lab:** [`11_onnx_v2_and_vision_neural_lab.glnb`](../labs/11_onnx_v2_and_vision_neural_lab.glnb)

---

## 1. Why This Matters

Most ONNX deployments drag along a multi-megabyte native C++ shared library per platform, cross P/Invoke marshaling boundaries on every inference call, and quietly turn `0.5 ms` models into `4 ms` wrapper-overhead stories. `Glacier.Onnx 2.0.0` parses `.onnx`, `.tflite`, TensorFlow `.pb`, and `.safetensors` models in pure C# (`net10.0`, `<IsAotCompatible>true</IsAotCompatible>`), folds constants and fuses `Conv+Relu`/`Gemm+Gelu` via `GraphOptimizer`, and runs steady-state inference inside a reusable `ExecutionWorkspace` with `0 B` managed heap growth.

When a discrete GPU is available, `Glacier.Onnx.Gpu` partitions supported subgraphs onto CUDA, AMD ROCm/HIP COv5, Vulkan 1.3 SPIR-V, or Windows DirectML/D3D12—and throws `PlatformNotSupportedException` if you explicitly demand hardware that does not exist on the machine instead of silently faking GPU acceleration on the CPU.

---

## 2. Mental Model & Architecture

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
    Model["ONNX / TFLite / Safetensors\n(Opset 21-23 + MemoryMappedTensorStore)"] --> Opt["GraphOptimizer + ConstantFoldingPass\n(FusedConvRelu, FusedGemmGelu)"]
    Opt --> Plan["BufferPlanner + ShapeInferenceEngine\n(Slot Reuse Plan)"]
    Plan --> Session["GraphSession"]
    Session -->|"CPU SIMD (AVX-512 / AVX-VNNI)"| Ws["ExecutionWorkspace\n(0 B Steady-State Run)"]
    Session -->|"IGraphSubgraphBackend"| Gpu["GlacierGpuGraphBackend\n(CUDA / HIP / Vulkan / DirectML)"]
```

- **Compile-Once, Run-Zero-Alloc:** `GraphSession.Compile(graph)` executes `GraphOptimizer.Optimize`, `ConstantFoldingPass.Run`, `BufferPlanner.Plan`, and `ShapeInferenceEngine.InferShapes` upfront. Each worker thread allocates one `ExecutionWorkspace` (`session.CreateWorkspace()`), warms a shape once, and reuses pre-pinned `RuntimeTensor` slots on every subsequent `session.Run(inputs, outputs, workspace)`.
- **Opset 21–23 + Block Quantization:** Native pure-C# operators cover `GroupQueryAttention` (with KV cache), `RotaryEmbedding`, `RMSNormalization`, `GroupNormalization`, `MatMulNBits` (INT4/UINT4 block-quantized GEMV/GEMM), `TopK`, `NonMaxSuppression`, `GridSample`, `ScatterND`, and `Einsum`.

---

## 3. Guided Walkthrough

### Before vs. After: Per-Call `Dictionary<string, RuntimeTensor>` vs. `ExecutionWorkspace`

Allocating input/output dictionaries and `float[]` arrays on every frame creates steady GC work even when weights live in unmanaged memory. Passing `ReadOnlySpan<NamedTensorView>` or contiguous `Span<float>` into `ExecutionWorkspace` removes heap allocations entirely:

```csharp
using System;
using Glacier.Onnx.Ir;
using Glacier.Onnx.Runtime;
using Glacier.Onnx.Runtime.Operators;

using var graph = new GlacierGraph { Name = "rms_proj" };
graph.Inputs.Add(new GlacierValueInfo { Name = "x", DataType = GlacierDataType.Float32, Shape = [1, 4] });
graph.Outputs.Add(new GlacierValueInfo { Name = "y", DataType = GlacierDataType.Float32, Shape = [1, 2] });
graph.Initializers["w"] = GlacierTensor.FromFloats("w", [1f, -0.5f, 0.5f, 0.25f, 0.25f, 1f, -0.25f, 0.75f], 4, 2);
graph.Initializers["b"] = GlacierTensor.FromFloats("b", [0f, 0f], 2);

var mm = new GlacierNode { Name = "mm", OpType = GlacierOpType.Gemm };
mm.Inputs.AddRange(["x", "w", "b"]);
mm.Outputs.Add("h");
var relu = new GlacierNode { Name = "relu", OpType = GlacierOpType.Relu };
relu.Inputs.Add("h");
relu.Outputs.Add("y");
graph.Nodes.AddRange([mm, relu]);

using var session = GraphSession.Compile(graph);
ExecutionWorkspace workspace = session.CreateWorkspace();

Span<float> input = [1f, 2f, 3f, 4f];
Span<float> output = stackalloc float[2];

session.Run(input, output, workspace); // Warm-up JIT & workspace slots
long b0 = GC.GetAllocatedBytesForCurrentThread();
session.Run(input, output, workspace); // 0 B steady-state execution
long steadyAlloc = GC.GetAllocatedBytesForCurrentThread() - b0;
Console.WriteLine($"Out=[{output[0]:F2}, {output[1]:F2}], SteadyAlloc={steadyAlloc} B");
```

### Block-Quantized `MatMulNBits` & `GroupQueryAttention`

When squeezing 4-bit LLM weights onto an edge CPU, `BlockQuantizedOps.MatMulNBits` unpacks INT4/UINT4 nibbles directly inside SIMD kernels without expanding the full weight matrix to `FP32`:

```csharp
byte[] bPacked = new byte[2 * 8]; // N=2, K=4, blockSize=16 -> 8 bytes per block
bPacked[0] = 0xA9; bPacked[1] = 0x78;
bPacked[8] = 0x89; bPacked[9] = 0x86;

RuntimeTensor mm4 = BlockQuantizedOps.MatMulNBits(
    RuntimeTensor.FromFloats([1f, 2f, 3f, 4f], 1, 4),
    new RuntimeTensor(GlacierDataType.UInt8, [2, 1, 8]) { ByteData = bPacked },
    RuntimeTensor.FromFloats([0.5f, 1.0f], 2, 1),
    bias: RuntimeTensor.FromFloats([0.25f, -0.5f], 2),
    kDim: 4, nDim: 2, bits: 4, blockSize: 16);
Console.WriteLine($"MatMulNBits[0]={mm4.AsFloats()[0]:F2}, [1]={mm4.AsFloats()[1]:F2}");
```

### Honest GPU Partitioning With `GlacierGpuGraphBackend`

Passing `new GlacierGpuGraphBackend(GpuBackendPreference.Auto)` to `GraphSession.Compile` partitions supported subgraphs onto CUDA, HIP, DirectML, or Vulkan. Requesting an absent hardware backend (such as `GpuBackendPreference.Metal` on Windows/Linux) throws `PlatformNotSupportedException` cleanly—because quietly falling back to CPU while pretending your GPU benchmark passed is just lying with extra steps.

Run the `Glacier.Onnx` tests locally (`-p:NuGetAudit=false` offline):

```powershell
dotnet test Glacier.Onnx/Glacier.Onnx.slnx -c Release -p:NuGetAudit=false --filter "Hardware!=Gpu"
```

---

## 4. Common Pitfalls & Debugging

1. **Sharing one `ExecutionWorkspace` concurrently across threads:** `ExecutionWorkspace` owns mutable intermediate activation slots. Give each worker thread its own `session.CreateWorkspace()` instance while sharing the immutable `GraphSession`.
2. **Expecting `0 B` on the first inference after a dynamic shape change:** Resizing dynamic batch or sequence dimensions (`[1, 3, 224, 224]` -> `[4, 3, 224, 224]`) triggers `DynamicShapeState` plan specialization once per unseen shape. Warm each target shape before asserting `0 B`.
3. **Loading external tensor data outside the model root:** `ExternalData` guards reject `..` path-traversal segments (`InvalidOperationException` / `UnauthorizedAccessException`) so untrusted ONNX manifests cannot read arbitrary host files.
4. **Assuming `GpuBackendPreference.Cuda` silently falls back to CPU:** Explicit backend enums throw `PlatformNotSupportedException` when the driver or device is absent; pass `backend: null` for CPU SIMD or wrap explicit GPU probes in `[Trait("Hardware", "Gpu")]`.

---

## 5. Hands-On Exercise

Open [Lab 11](../labs/11_onnx_v2_and_vision_neural_lab.glnb) and inspect Cell 1, or build a standalone snippet that compiles a 2-node `RMSNormalization -> Gemm` graph (`x: [1, 2]`, `gamma: [2]`, `w: [2, 2]`, `b: [2]`), runs a warm-up pass, and asserts `GC.GetAllocatedBytesForCurrentThread()` delta is `0L`.

<details>
<summary>Worked Solution</summary>

```csharp
using System;
using Glacier.Onnx.Ir;
using Glacier.Onnx.Runtime;

using var g = new GlacierGraph { Name = "rms_mm" };
g.Inputs.Add(new GlacierValueInfo { Name = "x", DataType = GlacierDataType.Float32, Shape = [1, 2] });
g.Outputs.Add(new GlacierValueInfo { Name = "y", DataType = GlacierDataType.Float32, Shape = [1, 2] });
g.Initializers["gamma"] = GlacierTensor.FromFloats("gamma", [1.0f, 1.0f], 2);
g.Initializers["w"] = GlacierTensor.FromFloats("w", [0.8f, 0.2f, -0.4f, 1.1f], 2, 2);
g.Initializers["b"] = GlacierTensor.FromFloats("b", [0f, 0f], 2);

var rms = new GlacierNode { Name = "rms", OpType = GlacierOpType.RMSNormalization };
rms.Inputs.AddRange(["x", "gamma"]);
rms.Outputs.Add("normed");

var mm = new GlacierNode { Name = "mm", OpType = GlacierOpType.Gemm };
mm.Inputs.AddRange(["normed", "w", "b"]);
mm.Outputs.Add("y");
g.Nodes.AddRange([rms, mm]);

using var session = GraphSession.Compile(g);
ExecutionWorkspace ws = session.CreateWorkspace();
Span<float> x = [3.0f, 4.0f];
Span<float> y = stackalloc float[2];

session.Run(x, y, ws);
long b0 = GC.GetAllocatedBytesForCurrentThread();
session.Run(x, y, ws);
long delta = GC.GetAllocatedBytesForCurrentThread() - b0;
Console.WriteLine($"y=[{y[0]:F4}, {y[1]:F4}], SteadyAlloc={delta} B");
```

</details>

---

## 6. Self-Check

1. **What happens inside `GraphSession.Compile` before any tensor data arrives?**
   <details>
   <summary>Answer</summary>
   `GraphOptimizer.Optimize` fuses patterns like `Conv+Relu`, `ConstantFoldingPass` collapses static subgraphs, `BufferPlanner` computes lifetime-aware slot reuse, and `ShapeInferenceEngine` propagates shapes in topological order.
   </details>

2. **Why does `ExecutionWorkspace` eliminate steady-state GC allocations across `session.Run` calls?**
   <details>
   <summary>Answer</summary>
   It pre-allocates `RuntimeTensor` slots and `BufferPool` activation buffers sized to `ExecutionPlan.TotalUnifiedSlots`, reusing them across calls when input shapes match.
   </details>

3. **How does `GlacierGpuGraphBackend` handle a request for `GpuBackendPreference.Metal` on Windows or Linux?**
   <details>
   <summary>Answer</summary>
   It throws `PlatformNotSupportedException` immediately rather than silently falling back to CPU execution.
   </details>

---

[Track 5 Overview](../track_05_v2_edge_ui_graphics.md) · [Next: Module 2 — Desktop 2.0 & Mobile 2.0 Native UI](module-02.md)
