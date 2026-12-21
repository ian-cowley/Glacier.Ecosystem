![Glacier Ecosystem Banner](assets/banner.jpg)

# Glacier Ecosystem

[![Docs & Labs CI](https://github.com/ian-cowley/Glacier.Ecosystem/actions/workflows/docs-check.yml/badge.svg)](https://github.com/ian-cowley/Glacier.Ecosystem/actions/workflows/docs-check.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-0891b2.svg)](LICENSE)
[![.NET 10+](https://img.shields.io/badge/.NET-10%2B-512bd4.svg)](https://dotnet.microsoft.com/)
[![47 Repositories](https://img.shields.io/badge/Public%20Repos-47-06b6d4.svg)](CATALOG.md)
[![Glacier Software](https://img.shields.io/badge/Glacier-Software-0891b2.svg)](https://glaciersoftware.dev/)

**Glacier** is a suite of **47 active public `.NET 10+` repositories** (46 library and app repositories plus this `Glacier.Ecosystem` hub) built in pure C# to keep columnar analytics, scientific computing, computer vision, GraphRAG, and GPU inference inside one zero-copy process address space. Following the **Wave 1 & Wave 2 `v2.0.0` releases** and the **December 2026 Apple Silicon M6 `v2.1.0` rollout** (22 repositories updated and live on `nuget.org`), Glacier ships unified multi-vendor GPU acceleration (CUDA, ROCm/HIP, Vulkan 1.3, D3D12 / DirectML, and Metal 4 on Apple11), ARM64 NEON (`AdvSimd.Arm64`), Parquet v2 / standard Apache Arrow IPC, analytical T-SQL (`WITH` CTEs, window functions, set operations), DiskANN/Vamana + INT4 vector search, FlashAttention + `FP16`/`BF16` autograd, reactive DAG notebooks, and verified Native AOT analyzer safety.

![Glacier Ecosystem Architecture](assets/ecosystem_architecture.jpg)

---

## Why Glacier Exists

Conventional data science and AI stacks stitch incompatible C, C++, Rust, and Python runtimes across JSON, Pickle, HTTP, and IPC boundaries. Every boundary copies memory, adds serialization latency, and forces engineering teams to ship multi-gigabyte containers alongside `.NET` production services.

Glacier runs every layer natively on **.NET 10**:
- **Zero-Copy Shared Address Space:** Columnar Arrow-aligned buffers, Parquet v2 / standard `ARROW1` streams, `Span<T>` image frames, CSR knowledge graphs, and unmanaged tensor slabs share memory directly in-process.
- **Bare-Metal Multi-Vendor GPU Fabric:** SIMD kernels (`Vector512<T>`, `Vector256<T>`, AVX-512, AVX-VNNI, ARM64 NEON `AdvSimd.Arm64`) pair with unified `Glacier.Gpu v2.1.0` compute paths across NVIDIA CUDA PTX, AMD ROCm/HIP COv5 `.hsaco` (`gfx1100`/`gfx1150`/`gfx1200`/`gfx90a`/`gfx942`), Vulkan 1.3 SPIR-V, Direct3D 12 / DirectML, and Apple Silicon M6 Metal 4 (`MTLGPUFamilyApple11`, zero-copy `MTLStorageModeShared` UMA).
- **Native AOT & Deterministic Memory:** Core engines target `<IsAotCompatible>true</IsAotCompatible>` with `<EnableTrimAnalyzer>true</EnableTrimAnalyzer>` and `<EnableAotAnalyzer>true</EnableAotAnalyzer>`, enforcing steady-state `0 B` heap allocation guarantees on hot paths.

---

## Navigation Hub

| Guide | What You Will Find | Best For |
| :--- | :--- | :--- |
| **[Your First 15 Minutes](GETTING_STARTED.md)** | Install `.NET 10`, pick a starting package, and run your first 10-line C# or notebook example | Newcomers starting from scratch |
| **[Repository Catalog](CATALOG.md)** | Directory of all 47 active public Glacier repositories (46 library & app repos + `Glacier.Ecosystem` hub) grouped by pillar and tier | Exploring what exists |
| **[Python-to-Glacier Rosetta Stone](PYTHON_TO_GLACIER.md)** | Side-by-side mapping and code translations from 25+ Python libraries to Glacier C# | Python developers migrating |
| **[Package Decision Guide](DECISION_GUIDE.md)** | Flowcharts and comparison tables resolving overlapping libraries | Choosing the right package |
| **[Architecture Blueprint (Arc42)](ARCHITECTURE.md)** | Formal 12-section architecture (`DMC-GLACIER-ECOSYSTEM-040-001`) and C4 Mermaid models | Architects and contributors |
| **[Apple Silicon M6 Benchmarks](APPLE_SILICON_M6_BENCHMARKS.md)** | 81 steady-state Metal 4 (`Apple11`) and ARM64 NEON (`AdvSimd.Arm64`) measurements plus the 22-repo NuGet rollout table | Apple Silicon and GPU engineers |
| **[End-to-End Use Cases](use-cases/README.md)** | Six multi-package architectures combining 4–8 Glacier libraries in-process | Designing production systems |
| **[5-Track Training & Labs](training/README.md)** | 5 tracks, 20 hands-on modules, and 14 guided `.glnb`/`.ipynb` labs for `Glacier.Notebook` | Onboarding engineers |
| **[Standards & Testing Playbook](STANDARDS_AND_TESTING.md)** | `GLACIER-STD-DOCS-001`, `0 B` allocation rules, security checks, and 6-pillar UI test gates | Maintainers and reviewers |

---

## The Six Architectural Pillars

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
    P1["1. Data, SQL & Search\nPolaris · Sql · Chrono · Scrape"] --> ZC(("Zero-Copy\nIn-Process Fabric"))
    P2["2. SciPy-Class Math, ML & CV\nSci · ML · Vision · Onnx"] --> ZC
    P3["3. Tensors, GPU & Cluster\nTensor · Gpu · Quant · Inference"] --> ZC
    P4["4. Serving, Agents & GraphRAG\nServe · Rag · Vector · MemEx"] --> ZC
    P5["5. Viz, Desktop & IDEs\nPlot · Desktop · Studio · Notebook"] --> ZC
    P6["6. Security, Remote & Compression\nCodec · Shield · Remote"] --> ZC

    style P1 fill:#181a20,stroke:#10b981,color:#e5e7eb
    style P2 fill:#181a20,stroke:#06b6d4,color:#e5e7eb
    style P3 fill:#181a20,stroke:#8b5cf6,color:#e5e7eb
    style P4 fill:#181a20,stroke:#06b6d4,color:#e5e7eb
    style P5 fill:#181a20,stroke:#f59e0b,color:#e5e7eb
    style P6 fill:#181a20,stroke:#f43f5e,color:#e5e7eb
    style ZC fill:#06b6d4,stroke:#22d3ee,color:#06131a
```

| Pillar | Flagship Repositories | Replaces in Python / Legacy Stacks |
| :--- | :--- | :--- |
| **1. Data, SQL, Storage & Search** | `Glacier.Polaris` (`1.2.11`), `Glacier.Sql` (`2.0`), `Glacier.Formats` (`2.1`), `Glacier.Storage` (`1.3`), `Glacier.Chrono`, `Glacier.Forge`, `Glacier.Grep`, `Glacier.DocTree`, `Glacier.Scrape` (`2.0`), `Glacier.Pdf` | Pandas, Polars, DuckDB, SQLite, Parquet/Arrow, Ripgrep, BeautifulSoup, Scrapy, PyMuPDF/pdfplumber |
| **2. Science, Classical ML & Vision** | `Glacier.Sci` (`1.1`), `Glacier.ML` (`2.1`), `Glacier.Vision` (`2.1`), `Glacier.Onnx` (`2.1`), `Glacier.Data` (`2.0`) | SciPy, Scikit-Learn/XGBoost/SHAP, OpenCV, ONNX Runtime, PyTorch/Keras DataLoaders |
| **3. Deep Learning & GPU Compute** | `Glacier.Tensor` (`2.1`), `Glacier.Gpu` (`2.1`), `Glacier.Compute`, `Glacier.Quant` (`1.7`), `Glacier.Tune` (`1.10`), `Glacier.Cluster` (`1.5`), `Glacier.Engine`, `Glacier.Inference` (`1.16`) | PyTorch, CuPy, bitsandbytes, Unsloth/PEFT, Ray, llama.cpp |
| **4. Serving, Agents & GraphRAG** | `Glacier.Serve` (`1.12`), `Glacier.Cli`, `Glacier.Agent` (`1.12`), `Glacier.Rag`, `Glacier.Vector` (`2.1`), `Glacier.Graph`, `Glacier.MemEx` (`1.6.3`), `Glacier.Bundle`, `Glacier.Clavier` (`1.3`), `Glacier.Inkling2` | vLLM, Ollama, FastAPI, LangChain, ChromaDB/DiskANN, Neo4j |
| **5. Visualization, UIs & IDEs** | `Glacier.Plot` (`2.1`), `Glacier.Graphics` (`2.1`), `Glacier.Media` (`1.3`), `Glacier.Desktop` (`2.0`), `Glacier.Mobile` (`2.0`), `Glacier.Game` (`2.1`), `Glacier.Studio`, `SpanCoder`, `Glacier.Notebook` (`2.0`), `Glacier.Showcase` | Matplotlib, Plotly, Pillow/Cairo, Jupyter/Marimo, Tkinter/PyQt, VS Code, ReportLab |
| **6. Security, Crypto & Remote** | `Glacier.Codec` (`1.8`), `Glacier.Shield`, `Glacier.Remote` | Cryptography, PQC scanners, VNC/RDP bridges |

---

## Quick Start

1. Follow [Your First 15 Minutes with Glacier](GETTING_STARTED.md) for SDK setup and a 10-line console example.
2. Read [Coming from Python?](PYTHON_TO_GLACIER.md) if you already work in NumPy, Pandas, SciPy, PyTorch, or OpenCV.
3. Pick your learning path in [Training Tracks](training/README.md) and open the lab notebooks in [`Glacier.Notebook`](https://github.com/ian-cowley/Glacier.Notebook).
4. Launch any interactive desktop workbench from source:

```powershell
# Interactive C# + SQL + Polaris + Plot Notebook IDE
git clone https://github.com/ian-cowley/Glacier.Notebook.git
dotnet run --project Glacier.Notebook/src/Glacier.Notebook.App/Glacier.Notebook.App.csproj -c Release

# Zero-Alloc Classical Computer Vision Studio
git clone https://github.com/ian-cowley/Glacier.Vision.git
dotnet run --project Glacier.Vision/src/Glacier.Vision.App/Glacier.Vision.App.csproj -c Release

# Zero-Alloc HTML5/CSS Selector Inspector & Crawler
git clone https://github.com/ian-cowley/Glacier.Scrape.git
dotnet run --project Glacier.Scrape/src/Glacier.Scrape.App/Glacier.Scrape.App.csproj -c Release
```

---

## Credits & Support

Created by **Ian Cowley** — **[Glacier Software](https://glaciersoftware.dev/)** · MIT License ([LICENSE](LICENSE))

- **Website & Docs:** [glaciersoftware.dev](https://glaciersoftware.dev/)
- **All Repositories:** [github.com/ian-cowley](https://github.com/ian-cowley)
- **GitHub Sponsors:** [github.com/sponsors/ian-cowley](https://github.com/sponsors/ian-cowley)
- **Buy Me a Coffee:** [buymeacoffee.com/glaciersoftware](https://buymeacoffee.com/glaciersoftware)
