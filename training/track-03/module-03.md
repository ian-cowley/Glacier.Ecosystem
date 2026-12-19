[Training Hub](../README.md) / [Track 3: Zero-Alloc & GPU Systems](../track_03_zero_alloc_gpu.md) / **Module 3**

# Module 3: Reverse-Mode Autograd, FlashAttention, AMP & Quantization

**Estimated Time:** 90 minutes | **Packages:** [`Glacier.Tensor`](https://github.com/ian-cowley/Glacier.Tensor) (`v2.0.0`), [`Glacier.Data`](https://github.com/ian-cowley/Glacier.Data) (`v2.0.0`), [`Glacier.Onnx`](https://github.com/ian-cowley/Glacier.Onnx) (`v2.0.0`), [`Glacier.Quant`](https://github.com/ian-cowley/Glacier.Quant), [`Glacier.Tune`](https://github.com/ian-cowley/Glacier.Tune) | **Lab:** [`06_tensor_and_simd_gpu_lab.glnb`](../labs/06_tensor_and_simd_gpu_lab.glnb)

---

## Why This Matters

Moving tensors between a Python training process, a C++ quantization tool, and a `.NET` deployment server duplicates gigabytes of weights across RAM, disk, and PCIe. Keeping autograd, `AMP` mixed precision, Hadamard/block quantization, ONNX inference, and LoRA adapter updates inside one `.NET 10` process eliminates those cross-runtime hops.

`Glacier.Tensor 2.0.0` handles reverse-mode backpropagation over 64-byte aligned `NativeMemoryBlock<T>` slabs with `CheckpointScope` activation checkpointing (`0.580 ms/step`), `AutogradTape.Reset()` slab reuse, fused `FlashAttentionKernels` (`3.110 ms` CUDA / `3.66 ms` CPU / `8.997 ms` AMD HIP for `[2,8,512,64]`), native `Half`/`BFloat16` GPU GEMM (`5.15 / 4.67 TFLOPS` CUDA, `1.24 / 1.28 TFLOPS` HIP), and unified `DeviceResidentTensor<T>` across CUDA, ROCm/HIP COv5, Vulkan 1.3, and D3D12. `Glacier.Data 2.0.0` pairs with it for `ShardedParquetDataset`, `WebDataset` tar streaming, `GlacierModel` `AMP`/`GradScaler`, and `FsdpShardGroup`/`ZeroShardedCoordinator`; `Glacier.Onnx 2.0.0` runs compiled `ExecutionWorkspace` graphs at `0 B` steady-state (`1.191 us` MLP, `5.914 us` Conv+BN+Relu+GAP+FC) + `Glacier.Onnx.Gpu`; `Glacier.Quant` compresses weights (`Q8_0`, `Q4_K`); and `Glacier.Tune` trains low-rank adapters directly over frozen GGUF weights before merging back to GGUF.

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
    Data["Glacier.Data 2.0\nShardedParquet / WebDataset / AMP"] --> Tensor["Glacier.Tensor 2.0\nAutogradTape + CheckpointScope + FlashAttention"]
    Tensor -->|"StateDict.SaveSafeTensors\nOnnxGraphExporter"| Quant["Glacier.Quant / Onnx 2.0\nHadamard + Q8_0 / Q4_K / Workspace"]
    Quant -->|"GGUF / Block Formats"| Tune["Glacier.Tune\nGgufLoraModel + LoraTrainer"]
    Tune -->|"GgufMerger.Merge"| Out["Standalone Quantized GGUF\n(Q4_K / Q6_K / Q8_0 / F16)"]

    style Data fill:#131419,stroke:#0891b2,color:#e5e7eb
    style Tensor fill:#181a20,stroke:#06b6d4,color:#e5e7eb
    style Quant fill:#1e2028,stroke:#8b5cf6,color:#e5e7eb
    style Tune fill:#1e2028,stroke:#8b5cf6,color:#e5e7eb
    style Out fill:#131419,stroke:#0891b2,color:#e5e7eb
```

---

## Guided Walkthrough

### Before vs. After: Managed Arrays vs. Scoped `AutogradTape` + Unmanaged Slabs

Allocating `float[]` layers per training step traps intermediates in Gen2 until a full GC fires. Instead, `Glacier.Tensor` binds every tensor (`x`, `pred`, `lossTensor`) to a `using` scope and tracks intermediate masks/caches inside `using var tape = new AutogradTape();`:

```csharp
using Glacier.Tensor.Autograd;
using Glacier.Tensor.Core;
using Glacier.Tensor.Layers;
using Glacier.Tensor.Losses;
using Glacier.Tensor.Optimizers;
using Glacier.Tensor.Serialization;

using var x = TensorFloatExtensions.RandomUniform([4, 3, 16, 16], -1f, 1f, seed: 1);
using var targets = TensorFloatExtensions.Ones(4, 8, 8, 8);
using var net = new Sequential(new Conv2D(3, 8, 3, 1, 1, seed: 42), new BatchNorm2D(8), new MaxPool2D(2));
using var optimizer = new AdamW(net.Parameters, lr: 0.01f);

for (int epoch = 0; epoch < 10; epoch++)
{
    optimizer.ZeroGrad();
    using var tape = new AutogradTape();
    foreach (var p in net.Parameters) tape.Watch(p);

    using var pred = net.Forward(x);
    var (lossVal, lossTensor) = LossFunctions.MSELoss(pred, targets);
    using var _loss = lossTensor;

    tape.Backward(lossTensor);
    optimizer.Step();
}

StateDict.FromLayer(net).SaveSafeTensors("vision_ckpt.safetensors");
OnnxGraphExporter.Export(net, [1, 3, 16, 16], "vision_net.onnx");
```

When `tape.Dispose()` runs at the end of each epoch, all intermediate activations registered via `AutogradTape.TrackOwned` are released immediately back to unmanaged memory. For deeper transformers, wrapping forward evaluation in `CheckpointScope.Run(net, x)` drops activation VRAM/RAM by recomputing forward slices on demand during `Backward`, while `FlashAttentionKernels.Forward(q, k, v, outTensor, isCausal: true, logSumExpOut: lse)` avoids materializing the full `O(seqQ * seqK)` score matrix:

```csharp
using Glacier.Tensor.Compute;

using var q = TensorFloatExtensions.RandomUniform([1, 4, 64, 32], -1f, 1f, seed: 1);
using var k = TensorFloatExtensions.RandomUniform([1, 4, 64, 32], -1f, 1f, seed: 2);
using var v = TensorFloatExtensions.RandomUniform([1, 4, 64, 32], -1f, 1f, seed: 3);
using var attnOut = new Tensor<float>(1, 4, 64, 32);
using var lse = new Tensor<float>(1, 4, 64);

FlashAttentionKernels.Forward(q, k, v, attnOut, isCausal: true, logSumExpOut: lse);
```

### Paired `Glacier.Data 2.0.0` `BFloat16` AMP & `GradScaler` Training

Rather than writing custom micro-batch accumulation loops, `Glacier.Data 2.0.0` wires `PinnedBatchMemoryPool`, `AsyncPrefetchDataLoader`, `AmpDType.BFloat16` / `Float16` (`GradScaler`), and `FsdpShardGroup` behind `GlacierModel.Compile(..., new TrainingOptions { ... })` (see [Lab 12](../labs/12_formats_v2_and_data_loader_lab.glnb) for an end-to-end runnable walkthrough).

### Outlier Rotation & Block Quantization (`Glacier.Quant.Demo`)

In `Glacier.Quant/samples/Glacier.Quant.Demo/Program.cs`, a normalized Sylvester Hadamard rotation (`HadamardTransform.ApplySylvesterInPlace`) spreads outlier energy across channels before quantizing to `BlockQ8_0` (`32` elements/block) or `BlockQ4_K` (`256` elements/super-block):

```csharp
var q8Blocks = new BlockQ8_0[Count / BlockQ8_0.BlockSize];
float[] q8Recon = new float[Count];
SimdQuantizer.QuantizeRowQ8_0(source, q8Blocks);
SimdQuantizer.DequantizeRowQ8_0(q8Blocks, q8Recon);

var q4kBlocks = new BlockQ4_K[Count / BlockQ4_K.BlockSize];
float[] q4kRecon = new float[Count];
SimdQuantizer.QuantizeRowQ4_K(source, q4kBlocks);
SimdQuantizer.DequantizeRowQ4_K(q4kBlocks, q4kRecon);
```

Run the Pillar 2 & 3 demos locally:

```powershell
dotnet run -c Release -p:NuGetAudit=false --project Glacier.Tensor/samples/Glacier.Tensor.Demo/Glacier.Tensor.Demo.csproj
dotnet run -c Release -p:NuGetAudit=false --project Glacier.Data/samples/Glacier.Data.Demo/Glacier.Data.Demo.csproj
dotnet run -c Release -p:NuGetAudit=false --project Glacier.Quant/samples/Glacier.Quant.Demo/Glacier.Quant.Demo.csproj
dotnet run -c Release -p:NuGetAudit=false --project Glacier.Tune/samples/Glacier.Tune.Demo/Glacier.Tune.Demo.csproj -- --merge base.gguf adapter_model.bin merged.gguf
```

Verified `Glacier.Quant.Demo` output (`4,096` floats = `16,384 B`):

```text
Q8_0  |  16384 B ->  4352 B (3.76x) | RMSE: 0.002668 | Cosine: 0.999996
Q4_K  |  16384 B ->  2304 B (7.11x) | RMSE: 0.021599 | Cosine: 0.999741
```

### In-VRAM LoRA Fine-Tuning & Merging (`Glacier.Tune`)

`GgufLoraModel.Load(..., device: "auto")` memory-maps frozen base weights onto CUDA, AMD HIP, or CPU SIMD and allocates trainable `A`/`B` rank matrices (`LoraConfig`), while `LoraTrainer` runs activation-checkpointed SFT and `GgufMerger.Merge` writes a fused GGUF without touching Python:

```csharp
using var model = GgufLoraModel.Load("base.gguf", new LoraConfig { Rank = 16, Alpha = 32f }, device: "auto");
var dataset = ChatMlDataset.FromFile("train.jsonl", model.Tokenizer, maxSeqLength: 512);
using var trainer = new LoraTrainer(model, new TrainingArguments { Device = "auto", CheckpointActivations = true });
trainer.Train(dataset);
GgufMerger.Merge("base.gguf", "./fine_tuned_lora/adapter_model.bin", "./tuned-q8_0.gguf");
```

---

## Common Pitfalls & Debugging

1. **Forgetting `using` on `Tensor<T>` or `AutogradTape`:** `NativeMemoryBlock<T>` uses atomic reference counting (`AddRef`/`Dispose`) over unmanaged memory; missing `using` holds native slabs until finalization, inflating RSS across epochs.
2. **Non-multiple array lengths in `SimdQuantizer`:** `QuantizeRowQ8_0` requires `src.Length % 32 == 0` (`BlockQ8_0.BlockSize`), and `QuantizeRowQ4_K` requires `src.Length % 256 == 0` (`BlockQ4_K.BlockSize`). Pad or align weight rows before calling block quantizers.
3. **Calling `tape.Backward(loss)` without `tape.Watch(p)`:** Untracked parameters receive `null` or stale `.Grad` buffers. Call `optimizer.ZeroGrad()` and `tape.Watch(p)` inside every step's `AutogradTape` scope.
4. **Skipping Hadamard inverse/rotation pairing:** Rotating weights with `HadamardTransform.ApplySylvesterInPlace` without rotating matching activations (or baking the orthogonal transform into the paired linear projection) breaks output equivalence.

---

## Hands-On Exercise

Open [`labs/06_tensor_and_simd_gpu_lab.glnb`](../labs/06_tensor_and_simd_gpu_lab.glnb) (or write a small console snippet referencing `Glacier.Quant`) and extend `Glacier.Quant.Demo`'s `4,096`-float vector to apply `HadamardTransform.ApplySylvesterInPlace(rotated, blockLen: 512)` before `QuantizeRowQ4_K`, then compare `Q4_K` RMSE and cosine similarity with and without Hadamard rotation when a single outlier spike (`+25.0f`) is injected at index `17`.

<details>
<summary>Worked Solution</summary>

```csharp
using System;
using System.Numerics.Tensors;
using Glacier.Quant.Kernels;

const int Count = 4096;
float[] source = new float[Count];
for (int i = 0; i < Count; i++)
    source[i] = MathF.Sin(i * 0.037f) * 0.5f;
source[17] = 25.0f; // Channel outlier

// Direct Q4_K
float[] directRecon = RoundTripQ4K(source);
Console.WriteLine($"Direct Q4_K   | Cosine: {TensorPrimitives.CosineSimilarity(source, directRecon):F6}");

// Hadamard-rotated Q4_K (orthogonal: H * H = I)
float[] rotated = (float[])source.Clone();
HadamardTransform.ApplySylvesterInPlace(rotated, blockLen: 512);
float[] rotatedRecon = RoundTripQ4K(rotated);
HadamardTransform.ApplySylvesterInPlace(rotatedRecon, blockLen: 512); // Invert H
Console.WriteLine($"Hadamard Q4_K | Cosine: {TensorPrimitives.CosineSimilarity(source, rotatedRecon):F6}");

static float[] RoundTripQ4K(float[] input)
{
    var blocks = new BlockQ4_K[input.Length / BlockQ4_K.BlockSize];
    var output = new float[input.Length];
    SimdQuantizer.QuantizeRowQ4_K(input, blocks);
    SimdQuantizer.DequantizeRowQ4_K(blocks, output);
    return output;
}
```

</details>

---

## Self-Check

1. Why does `AutogradTape` maintain a `[ThreadStatic]` stack of active tapes?
<details>
<summary>Answer</summary>
It lets nested `using var inner = new AutogradTape();` blocks isolate local subgraphs cleanly and automatically restore the enclosing outer tape on disposal.
</details>

2. What block sizes do `SimdQuantizer.QuantizeRowQ8_0` and `SimdQuantizer.QuantizeRowQ4_K` expect?
<details>
<summary>Answer</summary>
`BlockQ8_0.BlockSize = 32` elements and `BlockQ4_K.BlockSize = 256` elements.
</details>

3. What happens during `GgufMerger.Merge` in `Glacier.Tune`?
<details>
<summary>Answer</summary>
It fuses trained low-rank LoRA deltas (`adapter_model.bin`) directly back into the quantized base GGUF weights and writes a standalone GGUF checkpoint (`Q4_K`, `Q6_K`, `Q8_0`, `F16`, `BF16`, or `F32`).
</details>

---

**Previous:** [Module 2: SIMD Kernels & Tail Parity](module-02.md) | **Track:** [Track 3: Zero-Alloc & GPU Systems](../track_03_zero_alloc_gpu.md) | **Next:** [Module 4: Bare-Metal GPU & Distributed Clusters](module-04.md)
