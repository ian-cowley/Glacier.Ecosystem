# Track 3: Zero-Allocation Systems, SIMD & Bare-Metal GPU

**Estimated Time:** 6 hours · **Prerequisites:** Familiarity with `Span<T>`, CPU caches, and GPU compute basics

---

## Module 1: `Span<T>` Arenas & Steady-State `0 B` Hot Paths

1. Replace heap array allocations in inner loops with `Span<T>`, `stackalloc`, and `ArrayPool<T>`.
2. Write an xUnit steady-state probe using `GC.GetAllocatedBytesForCurrentThread()` after warm-up and assert `0L`.
3. **Checkpoint:** Profile `Glacier.Sci.Benchmarks` and `Glacier.Scrape.Benchmarks` in `-c Release`.

## Module 2: `Vector512<T>` / `Vector256<T>` SIMD Kernels

1. Study `Glacier.Sci/Internal/SimdOps.cs` and `Glacier.Vision/Color/ColorConverter.cs` for runtime ISA dispatch (`Vector512`, `Vector256`, `Vector128`, and scalar tails).
2. Test non-multiple input lengths (`n = 0, 1, 3, 7, 17`) alongside vector-aligned arrays (`n = 4096`).
3. **Checkpoint:** Verify bit-exact or `< 1e-12` numerical parity across SIMD and scalar fallback paths.

## Module 3: Autograd Tensors, Quantization & LoRA (`Glacier.Tensor` + `Glacier.Quant` + `Glacier.Tune`)

1. Build a reverse-mode autograd graph in `Glacier.Tensor` with mixed-precision AMP and `AdamW`.
2. Quantize weights (`Q4_K_M`, `Q8_0`, `FP8`) via `Glacier.Quant` and run in-VRAM LoRA updates via `Glacier.Tune`.
3. **Checkpoint:** Export and verify the merged GGUF weights locally with `Glacier.Cli`.

## Module 4: Heterogeneous GPU Pipelines (`Glacier.Gpu` + `Glacier.Compute` + `Glacier.Cluster`)

1. Inspect `Glacier.Compute` SSA graph compilation and arena VRAM sub-allocation.
2. Partition transformer layers across coordinator and worker GPUs using `Glacier.Inference.Distributed` and `INT8` framed wire activations.
3. **Checkpoint:** Run `Glacier.Cluster` benchmarks and verify zero decode-path GC collections.
