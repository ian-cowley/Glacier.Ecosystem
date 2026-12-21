# Use Case 04: Distributed Consumer-GPU LLM Cluster

![Distributed Consumer-GPU LLM Cluster](assets/uc04_llm_cluster.jpg)

**Packages:** [`Glacier.Gpu`](https://github.com/ian-cowley/Glacier.Gpu) (`2.0.0`), [`Glacier.Inference`](https://github.com/ian-cowley/Glacier.Inference), [`Glacier.Cluster`](https://github.com/ian-cowley/Glacier.Cluster), [`Glacier.Tensor`](https://github.com/ian-cowley/Glacier.Tensor) (`2.0.0`), [`Glacier.Data`](https://github.com/ian-cowley/Glacier.Data) (`2.0.0`), [`Glacier.Quant`](https://github.com/ian-cowley/Glacier.Quant), [`Glacier.Tune`](https://github.com/ian-cowley/Glacier.Tune), [`Glacier.Engine`](https://github.com/ian-cowley/Glacier.Engine), [`Glacier.Studio`](https://github.com/ian-cowley/Glacier.Studio)

## Problem Solved

Large 14B–35B models exceed the VRAM of a single laptop or workstation GPU, and standard Python serving wastes memory on static KV caches. Glacier splits transformer layers across heterogeneous GPUs with quantized wire activations and PagedAttention.

## Topology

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
    Studio["Cluster Cockpit\nGlacier.Studio"] -->|"Orchestrate & Monitor"| Coord["Stage 0 Coordinator\nGlacier.Inference"]
    Coord -->|"64B Framed INT8 Activations"| Net["System.IO.Pipelines\nGlacier.Cluster"]
    Net -->|"Stage 1 Layers"| Worker["Stage 1 Worker\nGlacier.Inference (Worker)"]
    Quant["Q4_K_M / AWQ / NariQ\nGlacier.Quant"] --> Coord
    Tune["In-VRAM LoRA / DPO\nGlacier.Tune"] --> Coord

    style Studio fill:#181a20,stroke:#f59e0b,color:#e5e7eb
    style Coord fill:#181a20,stroke:#8b5cf6,color:#e5e7eb
    style Net fill:#181a20,stroke:#8b5cf6,color:#e5e7eb
    style Worker fill:#181a20,stroke:#8b5cf6,color:#e5e7eb
    style Quant fill:#181a20,stroke:#8b5cf6,color:#e5e7eb
    style Tune fill:#181a20,stroke:#8b5cf6,color:#e5e7eb
```

## Key Capabilities

- **Unified Multi-Vendor GPU Fabric (`Glacier.Gpu 2.0.0`):** `GpuBuffer<T>`, `DeviceSync`, `PinnedHostBuffer<T>`, `GpuBufferPool<T>`, and multi-arch Code Object V5 `HsacoBundle` connect NVIDIA CUDA (`CudaGraphExecutor`), AMD ROCm/HIP (`AmdRdnaEngine`), Vulkan 1.3 (`VulkanMegaArena` + BDA), and Direct3D 12 (`D3D12TransferContext`).
- **Quantized Wire Transport:** Shrinks inter-node hidden-state frames (`FP32` to `INT8`/`FP8`, `5,124 B` per token at Dim `5120`) with SIMD quantization kernels.
- **Speculative Pipeline Overlap:** Stage 0 drafts token $N+1$ concurrently while Stage 1 evaluates the LM head on token $N$.
- **Distributed Training, FlashAttention & LoRA (`Glacier.Tensor 2.0.0` / `Data 2.0.0` / `Tune`):** Train with `FlashAttentionKernels`, native `Half`/`BFloat16` GEMM, `CheckpointScope`, `FsdpShardGroup`/`ZeroShardedCoordinator`, and `DistributedCheckpointer`, or fine-tune frozen GGUF LoRA adapters in VRAM.
- **Unified-Memory APU Support (`Glacier.Engine`):** Targets Zen 5 AVX-512 + Vulkan RADV on unified-memory Strix Point hardware (formerly `Glacier.Strix`).

See [Track 3: Zero-Alloc & GPU Systems](../training/track_03_zero_alloc_gpu.md) and [Lab 06](../training/labs/06_tensor_and_simd_gpu_lab.glnb).
