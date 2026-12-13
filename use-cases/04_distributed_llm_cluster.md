# Use Case 04: Distributed Consumer-GPU LLM Cluster

**Packages:** `Glacier.Inference`, `Glacier.Inference.Distributed`, `Glacier.Cluster`, `Glacier.Quant`, `Glacier.Tune`, `Glacier.Strix`, `Glacier.Studio`

## Problem Solved

Large 14B–35B models exceed the VRAM of a single laptop or workstation GPU, and standard Python serving wastes memory on static KV caches. Glacier splits transformer layers across heterogeneous GPUs with quantized wire activations and PagedAttention.

## Topology

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'darkMode': true }}}%%
flowchart LR
    Studio["Cluster Cockpit\nGlacier.Studio"] -->|"Orchestrate & Monitor"| Coord["Stage 0 Coordinator\nGlacier.Inference"]
    Coord -->|"64B Framed INT8 Activations"| Net["System.IO.Pipelines\nGlacier.Cluster"]
    Net -->|"Stage 1 Layers"| Worker["Stage 1 Worker\nGlacier.Inference.Distributed"]
    Quant["Q4_K_M / AWQ / LittleBit\nGlacier.Quant"] --> Coord
    Tune["In-VRAM LoRA / DPO\nGlacier.Tune"] --> Coord

    style Studio fill:#238636,stroke:#3fb950,color:#ffffff
    style Coord fill:#8957e5,stroke:#bc8cff,color:#ffffff
    style Net fill:#1f6feb,stroke:#58a6ff,color:#ffffff
    style Worker fill:#8957e5,stroke:#bc8cff,color:#ffffff
    style Quant fill:#238636,stroke:#3fb950,color:#ffffff
    style Tune fill:#1f6feb,stroke:#58a6ff,color:#ffffff
```

## Key Capabilities

- **Quantized Wire Transport:** Shrinks inter-node hidden-state frames (`FP32` to `INT8`/`FP8`) with SIMD quantization kernels.
- **Speculative Pipeline Overlap:** Stage 0 drafts token $N+1$ while Stage 1 evaluates the LM head on token $N$.
- **In-VRAM LoRA (`Glacier.Tune`):** Fine-tunes adapters over frozen GGUF weights without copying base tensors over PCIe.
- **Unified-Memory APU Support (`Glacier.Strix`):** Targets Zen 5 AVX-512 + Vulkan RADV on unified-memory Strix Point hardware.
