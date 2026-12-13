# Use Case 04: Distributed Consumer-GPU LLM Cluster

![Distributed Consumer-GPU LLM Cluster](assets/uc04_llm_cluster.jpg)

**Packages:** [`Glacier.Inference`](https://github.com/ian-cowley/Glacier.Inference), [`Glacier.Inference.Distributed`](https://github.com/ian-cowley/Glacier.Inference.Distributed), [`Glacier.Cluster`](https://github.com/ian-cowley/Glacier.Cluster), [`Glacier.Quant`](https://github.com/ian-cowley/Glacier.Quant), [`Glacier.Tune`](https://github.com/ian-cowley/Glacier.Tune), [`Glacier.Strix`](https://github.com/ian-cowley/Glacier.Strix), [`Glacier.Studio`](https://github.com/ian-cowley/Glacier.Studio)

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
    Net -->|"Stage 1 Layers"| Worker["Stage 1 Worker\nGlacier.Inference.Distributed"]
    Quant["Q4_K_M / AWQ / LittleBit\nGlacier.Quant"] --> Coord
    Tune["In-VRAM LoRA / DPO\nGlacier.Tune"] --> Coord

    style Studio fill:#181a20,stroke:#f59e0b,color:#e5e7eb
    style Coord fill:#181a20,stroke:#8b5cf6,color:#e5e7eb
    style Net fill:#181a20,stroke:#8b5cf6,color:#e5e7eb
    style Worker fill:#181a20,stroke:#8b5cf6,color:#e5e7eb
    style Quant fill:#181a20,stroke:#8b5cf6,color:#e5e7eb
    style Tune fill:#181a20,stroke:#8b5cf6,color:#e5e7eb
```

## Key Capabilities

- **Quantized Wire Transport:** Shrinks inter-node hidden-state frames (`FP32` to `INT8`/`FP8`, `5,124 B` per token at Dim `5120`) with SIMD quantization kernels.
- **Speculative Pipeline Overlap:** Stage 0 drafts token $N+1$ concurrently while Stage 1 evaluates the LM head on token $N$.
- **In-VRAM LoRA (`Glacier.Tune`):** Fine-tunes adapters over frozen GGUF weights without copying base tensors over PCIe.
- **Unified-Memory APU Support (`Glacier.Strix`):** Targets Zen 5 AVX-512 + Vulkan RADV on unified-memory Strix Point hardware.

See [Track 3: Zero-Alloc & GPU Systems](../training/track_03_zero_alloc_gpu.md) and [Lab 06](../training/labs/06_tensor_and_simd_gpu_lab.glnb).
