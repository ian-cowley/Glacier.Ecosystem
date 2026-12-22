# Glacier Package Decision Guide

Use these decision trees when two or more Glacier repositories sit in the same domain. New to the workspace? Run through [Your First 15 Minutes with Glacier](GETTING_STARTED.md) first.

---

## 1. Data, Tables, Time Series & Storage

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
flowchart TD
    Q{"What is your data workload?"}
    Q -->|"Analytical tables, joins, group-by"| Polaris["Glacier.Polaris\n(Columnar DataFrames)"]
    Q -->|"T-SQL CTEs, windows, set ops, WAL"| Sql["Glacier.Sql 2.0\n(T-SQL over Polaris)"]
    Q -->|"High-frequency timestamp ticks"| Chrono["Glacier.Chrono\n(Gorilla Time-Series)"]
    Q -->|"Page-level ACID B-tree / table store"| Storage["Glacier.Storage\n(Managed Storage Kernel)"]
    Q -->|"Parquet v1/v2 & Arrow IPC ARROW1"| Formats["Glacier.Formats 2.1\n(Columnar Codecs)"]
    Q -->|"Validate & bulk-load JSONL into SQL/PG"| Forge["Glacier.Forge\n(Bulk ETL Engine)"]

    style Q fill:#131419,stroke:#8b93a3,color:#e5e7eb
    style Polaris fill:#181a20,stroke:#10b981,color:#e5e7eb
    style Sql fill:#181a20,stroke:#06b6d4,color:#e5e7eb
    style Chrono fill:#181a20,stroke:#10b981,color:#e5e7eb
    style Storage fill:#181a20,stroke:#10b981,color:#e5e7eb
    style Formats fill:#181a20,stroke:#10b981,color:#e5e7eb
    style Forge fill:#181a20,stroke:#8b5cf6,color:#e5e7eb
```

---

## 2. Math, Machine Learning & Deep Learning

| If you need... | Use | Why |
| :--- | :--- | :--- |
| FFT, digital filters, distributions, hypothesis tests, ODEs, splines, sparse CG | **`Glacier.Sci` (`v1.1.0`)** | Dedicated zero-alloc `Span<double>` scientific and numerical toolkit (AVX-512 & ARM64 NEON) |
| Histogram GBDT (GOSS/EFB), `LinearTreeSHAP`, `ElasticNet`, `Hdbscan`, `Extended IsolationForest`, `KMeans` | **`Glacier.ML` (`v2.1.0`)** | Cache-aligned classical ML over `Glacier.Polaris` with `0.0 B/op` row inference and CUDA/ROCm HIP/Metal 4 kernels |
| Custom layers, reverse-mode autograd, `FlashAttentionKernels`, native `FP16`/`BF16`, `CheckpointScope` | **`Glacier.Tensor` (`v2.1.0`)** | Dynamic tape + unified `DeviceResidentTensor<T>` across CUDA, Metal 4 (`Apple11`), ROCm/HIP COv5, Vulkan 1.3, D3D12, and Ozaki-II FP64 |
| Sharded Parquet v2 / `WebDataset` ingestion, `GlacierModel` `AMP`/`GradScaler`, DDP/`FsdpShardGroup` | **`Glacier.Data` (`v2.0.0`)** | Pinned multi-worker pipelines, mixed-precision training loops, and consolidated/sharded SafeTensors checkpoints |
| Run pre-trained `.onnx` (Opset 21–23), `.tflite`, `.pb`, or `.safetensors` models in Native AOT | **`Glacier.Onnx` (`v2.1.0`)** | `0 B` `ExecutionWorkspace`, `MatMulNBits` INT4, tiled GQA, and multi-vendor `Glacier.Onnx.Gpu` (incl. Metal 4) |
| Sub-millisecond calibrated classification (`Choice`, `Noul`, `Score`) | **`Glacier.Clavier` (`v1.3.0`)** | Non-autoregressive System-1 policy routing with split conformal gates |

---

## 3. Vision, 2D Graphics, Plotting & Generative Media

| If you need... | Use | Why |
| :--- | :--- | :--- |
| Image filtering, Canny, FAST/ORB, 3D calibration/PnP/StereoSGBM, optical flow, GPU & neural CV | **`Glacier.Vision` (`v2.1.0`)** | Zero-alloc `ImageBuffer<T>`, `Glacier.Vision.Gpu` (CUDA/Metal 4/HIP/Vulkan/D3D12), `Glacier.Vision.Neural` (YOLO/SAM2/Depth/OCR), and `Glacier.Vision.Video` |
| Vector shapes, OpenType `kern`/`GPOS`/`GSUB`, PNG/JPEG/WebP codecs, SVG, `GpuTileComputeRasterizer`, PDF 1.7 | **`Glacier.Graphics` (`v2.1.0`)** | Pure managed 2D rasterizer, SPIR-V 1.3/WGSL tile-compute bridge, and vector SVG/PDF 1.7 writer |
| Extract text from PDFs, repair corrupt `/ToUnicode`, sanitize HTML `@font-face` | **`Glacier.Pdf`** | Native AOT PDF/HTML parser with AVX-512 visual glyph recovery |
| 60 FPS scientific charts, `OhlcPlot`/`CandlestickPlot`, `ContourPlot`, `Surface3DPlot`, GPU decimation | **`Glacier.Plot` (`v2.1.0`)** | SIMD & CUDA/Metal 4/HIP/Vulkan LTTB/MinMax decimation over `Polaris`/`Tensor` with `Pan`/`ZoomAt`/`HitTest` |
| Neural image/video/speech generation (FLUX.1, Wan 2.1, TTS, Whisper STT) | **`Glacier.Media` (`v1.3.0`)** | Diffusion and audio pipelines built over `Glacier.Inference` |

---

## 4. Interactive Workbenches, UI Engines & IDEs

| Workbench / Engine | Best For | Stack |
| :--- | :--- | :--- |
| **`Glacier.Notebook` (`v2.0.0`)** | Exploratory data science, Reactive DAG C#/SQL 2.0 cells, Roslyn IntelliSense, two-way widgets, `.ipynb` v4.5 | Roslyn + `Photino.Blazor` |
| **`Glacier.Studio`** | Autonomous AI coding assistant, AST symbol graph, and GPU cluster cockpit | `Glacier.Agent` + `Photino.Blazor` |
| **`SpanCoder`** | Lightweight multi-process code editor isolated against extension crashes | `Avalonia 11` + TCP IPC |
| **`Glacier.Vision` (`App` `v2.1.0`)** | Interactive 4K CV & neural pipeline studio with GPU selector, optical flow, depth, and live video | `Glacier.Vision` + `Photino.Blazor` |
| **`Glacier.Scrape` (`App` `v2.0.0`)** | Live CSS selector playground, Readability & Markdown extractor, and Sitemap/RSS/Atom crawl tester | `Glacier.Scrape` + `Photino.Blazor` |
| **`Glacier.Desktop` (`v2.0.0`)** | Native AOT desktop apps with `IGpuSwapchain` (D3D12/Vulkan/Metal), Flexbox/Grid, widget kit, `1M`-row grid | Pure C# + `D3D12` / `Vulkan` |
| **`Glacier.Mobile` (`v2.0.0`)** | Native AOT iOS/Android UI (`FlexLayout`, `VirtualList`, `SemanticsTree`), `VulkanMobileSwapchain`, `GlacierOnnxEdgeRunner` | Pure C# + `Vulkan` / `Metal` / `Skia` |
| **`Glacier.Game` (`v2.1.0`)** | Parallel 256-bit ECS, BVH/CCD/XPBD physics, D3D12/Vulkan `GpuSpriteRenderer`, spatial audio, GPU RL bridges | Pure C# + `Glacier.Desktop` + `Glacier.Gpu` |
| **`Glacier.Showcase`** | Browser-hosted live cockpit comparing CPU vs GPU benchmarks across 15 libraries | ASP.NET Core Blazor |

---

## 5. LLM Serving, Local Inference, Vector Search & RAG

- **Want a single CLI tool to run, tune, or serve GGUF models?** Start with **`Glacier.Cli`**.
- **Want an embeddable HTTP/OpenAI/KServe v2 microservice?** Use **`Glacier.Serve`** (wraps `Glacier.Inference`).
- **Spanning multiple consumer GPUs across LAN nodes?** Pair **`Glacier.Inference` (`v1.16.0`)** + **`Glacier.Cluster` (`v1.5.0`)** + **`Glacier.Gpu` (`v2.1.0`)** for pipeline-parallel stages and `PqcClusterTransport`.
- **Choosing a vector index in `Glacier.Vector` (`v2.1.0`)?** Use **`HnswVectorIndex`** for `0 B` in-memory graph recall (`70,899 QPS`), **`VamanaVectorIndex`** for DiskANN-style bounded-degree graphs (`24,860 QPS`, `99.5%` Recall@10) with `Compact()`, **`Int4QuantizedIndex`** (`39,717 QPS`) for 8x RAM savings, or **`CsvSvdMipsIndex`** for `100.0%` exact certified inner-product recall.
- **Building GraphRAG and long-term agent memory?** Combine **`Glacier.DocTree`** + **`Glacier.Vector` (`2.1.0`)** + **`Glacier.Graph`** + **`Glacier.Bundle`** + **`Glacier.MemEx` (`v1.6.3`)** (or call the unified **`Glacier.Rag`** facade).
