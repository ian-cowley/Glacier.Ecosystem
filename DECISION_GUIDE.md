# Glacier Package Decision Guide

Use these decision trees when two or more Glacier repositories sit in the same domain.

---

## 1. Data, Tables, Time Series & Storage

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'darkMode': true }}}%%
flowchart TD
    Q{"What is your data workload?"}
    Q -->|"Analytical tables, joins, group-by"| Polaris["Glacier.Polaris\n(Columnar DataFrames)"]
    Q -->|"SQL queries, triggers, WAL tables"| Sql["Glacier.Sql\n(T-SQL over Polaris)"]
    Q -->|"High-frequency timestamp ticks"| Chrono["Glacier.Chrono\n(Gorilla Time-Series)"]
    Q -->|"Page-level ACID B-tree / table store"| Storage["Glacier.Storage\n(Managed Storage Kernel)"]
    Q -->|"Read/write Parquet or Arrow IPC files"| Formats["Glacier.Formats\n(Columnar Codecs)"]
    Q -->|"Validate & bulk-load JSONL into SQL/PG"| Forge["Glacier.Forge\n(Bulk ETL Engine)"]

    style Q fill:#30363d,stroke:#8b949e,color:#ffffff
    style Polaris fill:#1f6feb,stroke:#58a6ff,color:#ffffff
    style Sql fill:#1f6feb,stroke:#58a6ff,color:#ffffff
    style Chrono fill:#238636,stroke:#3fb950,color:#ffffff
    style Storage fill:#238636,stroke:#3fb950,color:#ffffff
    style Formats fill:#238636,stroke:#3fb950,color:#ffffff
    style Forge fill:#8957e5,stroke:#bc8cff,color:#ffffff
```

---

## 2. Math, Machine Learning & Deep Learning

| If you need... | Use | Why |
| :--- | :--- | :--- |
| FFT, digital filters, distributions, hypothesis tests, ODEs, splines, sparse CG | **`Glacier.Sci`** | Dedicated zero-alloc `Span<double>` scientific & numerical toolkit |
| Decision trees, GBDT, Random Forest, K-Means, PCA, regression on DataFrames | **`Glacier.ML`** | Cache-aligned classical tabular ML directly over `Glacier.Polaris` |
| Custom neural layers, reverse-mode autograd, mixed-precision GPU tensors | **`Glacier.Tensor`** | Full dynamic tape + CUDA/D3D12/Vulkan GEMM compute |
| Run pre-trained `.onnx`, `.tflite`, `.pb`, or Keras models in Native AOT | **`Glacier.Onnx`** | Fast model import and INT8/UINT8 SIMD runtime |
| Sub-millisecond calibrated classification (`Choice`, `Noul`, `Score`) | **`Glacier.Clavier`** | Non-autoregressive System-1 policy routing with split conformal gates |

---

## 3. Vision, 2D Graphics, Plotting & Generative Media

| If you need... | Use | Why |
| :--- | :--- | :--- |
| Image filtering, Canny edges, contours, FAST/ORB keypoints, homography, optical flow | **`Glacier.Vision`** | Classical CV operators over zero-copy `ImageBuffer<T>` |
| Vector shapes, bezier curves, TrueType text, PNG/JPEG codecs, PDF 1.7 export | **`Glacier.Graphics`** | Pure managed 2D rasterizer and font/image codec layer |
| Interactive 60 FPS scientific charts or statistical KDE/violin plots | **`Glacier.Plot` / `Glacier.StatsViz`** | SIMD LTTB decimation over 10M+ points (`Polaris` / `Tensor`) |
| Neural image/video/speech generation (FLUX.1, Wan 2.1, TTS, Whisper STT) | **`Glacier.Media`** | Diffusion/audio pipelines built over `Glacier.Inference` |

---

## 4. Interactive Workbenches & IDEs

| Workbench | Best For | Stack |
| :--- | :--- | :--- |
| **`Glacier.Notebook`** | Exploratory data science, C#/SQL/Markdown cells, `.ipynb` compatibility, inline plots | Roslyn + `Photino.Blazor` |
| **`Glacier.Studio`** | Autonomous AI coding assistant, AST symbol graph, and GPU cluster cockpit | `Glacier.Agent` + `Photino.Blazor` |
| **`SpanCoder`** | Lightweight multi-process code editor isolated against extension crashes | `Avalonia 11` + TCP IPC |
| **`Glacier.Vision` (`App`)** | Interactive CV pipeline tuning with split before/after slider & overlay inspection | `Glacier.Vision` + `Photino.Blazor` |
| **`Glacier.Scrape` (`App`)** | Live CSS selector playground, DOM tree inspection, and polite crawl testing | `Glacier.Scrape` + `Photino.Blazor` |
| **`Glacier.Showcase`** | Browser-hosted live cockpit comparing CPU vs GPU benchmarks across 15 libraries | ASP.NET Core Blazor |

---

## 5. LLM Serving, Local Inference & RAG

- **Want a single CLI tool to run/tune/serve GGUF models?** Start with **`Glacier.Cli`**.
- **Want an embeddable HTTP/OpenAI/KServe v2 microservice?** Use **`Glacier.Serve`** (wraps `Glacier.Inference`).
- **Spanning multiple consumer GPUs across LAN nodes?** Add **`Glacier.Inference.Distributed`** + **`Glacier.Cluster`**.
- **Building GraphRAG + long-term agent memory?** Combine **`Glacier.DocTree`** + **`Glacier.Vector`** + **`Glacier.Graph`** + **`Glacier.Bundle`** + **`Glacier.MemEx`** (or call the unified **`Glacier.Rag`** facade).
