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
    Q -->|"SQL queries, triggers, WAL tables"| Sql["Glacier.Sql\n(T-SQL over Polaris)"]
    Q -->|"High-frequency timestamp ticks"| Chrono["Glacier.Chrono\n(Gorilla Time-Series)"]
    Q -->|"Page-level ACID B-tree / table store"| Storage["Glacier.Storage\n(Managed Storage Kernel)"]
    Q -->|"Read/write Parquet or Arrow IPC files"| Formats["Glacier.Formats\n(Columnar Codecs)"]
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
| FFT, digital filters, distributions, hypothesis tests, ODEs, splines, sparse CG | **`Glacier.Sci`** | Dedicated zero-alloc `Span<double>` scientific and numerical toolkit |
| Decision trees, GBDT, Random Forest, K-Means, PCA, regression on DataFrames | **`Glacier.ML`** | Cache-aligned classical tabular ML directly over `Glacier.Polaris` |
| Custom neural layers, reverse-mode autograd, mixed-precision GPU tensors | **`Glacier.Tensor`** | Full dynamic tape + CUDA/D3D12/Vulkan GEMM compute |
| Run pre-trained `.onnx`, `.tflite`, `.pb`, or Keras models in Native AOT | **`Glacier.Onnx`** | Fast model import and INT8/UINT8 SIMD runtime |
| Sub-millisecond calibrated classification (`Choice`, `Noul`, `Score`) | **`Glacier.Clavier`** | Non-autoregressive System-1 policy routing with split conformal gates |

---

## 3. Vision, 2D Graphics, Plotting & Generative Media

| If you need... | Use | Why |
| :--- | :--- | :--- |
| Image filtering, Canny edges, contours, FAST/ORB keypoints, homography, optical flow | **`Glacier.Vision`** | Classical CV operators over zero-copy `ImageBuffer<T>` |
| Vector shapes, bezier curves, TrueType text, PNG/JPEG codecs, PDF 1.7 export | **`Glacier.Graphics`** | Pure managed 2D rasterizer and font/image/PDF 1.7 writer |
| Extract text from PDFs, repair corrupt `/ToUnicode`, sanitize HTML `@font-face` | **`Glacier.Pdf`** | Native AOT PDF/HTML parser with AVX-512 visual glyph recovery |
| Interactive 60 FPS scientific charts and LTTB decimation | **`Glacier.Plot`** | SIMD LTTB decimation over 10M+ points (`Polaris` / `Tensor`) |
| Neural image/video/speech generation (FLUX.1, Wan 2.1, TTS, Whisper STT) | **`Glacier.Media`** | Diffusion and audio pipelines built over `Glacier.Inference` |

---

## 4. Interactive Workbenches & IDEs

| Workbench | Best For | Stack |
| :--- | :--- | :--- |
| **`Glacier.Notebook`** | Exploratory data science, C#/SQL/Markdown cells, `.ipynb` compatibility, inline plots | Roslyn + `Photino.Blazor` |
| **`Glacier.Studio`** | Autonomous AI coding assistant, AST symbol graph, and GPU cluster cockpit | `Glacier.Agent` + `Photino.Blazor` |
| **`SpanCoder`** | Lightweight multi-process code editor isolated against extension crashes | `Avalonia 11` + TCP IPC |
| **`Glacier.Vision` (`App`)** | Interactive CV pipeline tuning with split before/after slider and overlay inspection | `Glacier.Vision` + `Photino.Blazor` |
| **`Glacier.Scrape` (`App`)** | Live CSS selector playground, DOM tree inspection, and polite crawl testing | `Glacier.Scrape` + `Photino.Blazor` |
| **`Glacier.Showcase`** | Browser-hosted live cockpit comparing CPU vs GPU benchmarks across 15 libraries | ASP.NET Core Blazor |

---

## 5. LLM Serving, Local Inference & RAG

- **Want a single CLI tool to run, tune, or serve GGUF models?** Start with **`Glacier.Cli`**.
- **Want an embeddable HTTP/OpenAI/KServe v2 microservice?** Use **`Glacier.Serve`** (wraps `Glacier.Inference`).
- **Spanning multiple consumer GPUs across LAN nodes?** Pair **`Glacier.Inference`** + **`Glacier.Cluster`** for pipeline-parallel stages and `PqcClusterTransport`.
- **Building GraphRAG and long-term agent memory?** Combine **`Glacier.DocTree`** + **`Glacier.Vector`** + **`Glacier.Graph`** + **`Glacier.Bundle`** + **`Glacier.MemEx`** (or call the unified **`Glacier.Rag`** facade).
