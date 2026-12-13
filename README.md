![Glacier Ecosystem Banner](assets/banner.jpg)

# Glacier Ecosystem

[![Docs & Labs CI](https://github.com/ian-cowley/Glacier.Ecosystem/actions/workflows/docs-check.yml/badge.svg)](https://github.com/ian-cowley/Glacier.Ecosystem/actions/workflows/docs-check.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-0891b2.svg)](LICENSE)
[![.NET 10+](https://img.shields.io/badge/.NET-10%2B-512bd4.svg)](https://dotnet.microsoft.com/)
[![49 Repositories](https://img.shields.io/badge/Public%20Repos-49-06b6d4.svg)](CATALOG.md)
[![Glacier Software](https://img.shields.io/badge/Glacier-Software-0891b2.svg)](https://glaciersoftware.dev/)

**Glacier** is a suite of **49 public `.NET 10+` repositories** (plus companion workspace operational and verification modules) built in pure C# to keep columnar analytics, scientific computing, computer vision, GraphRAG, and GPU inference inside one zero-copy process address space.

![Glacier Ecosystem Architecture](assets/ecosystem_architecture.jpg)

---

## Why Glacier Exists

Conventional data science and AI stacks stitch incompatible C, C++, Rust, and Python runtimes across JSON, Pickle, HTTP, and IPC boundaries. Every boundary copies memory, adds serialization latency, and forces engineering teams to ship multi-gigabyte containers alongside `.NET` production services.

Glacier runs every layer natively on **.NET 10**:
- **Zero-Copy Shared Address Space:** Columnar Arrow-aligned buffers, `Span<T>` image frames, CSR knowledge graphs, and unmanaged tensor slabs share memory directly in-process.
- **Bare-Metal Hardware Dispatch:** SIMD kernels (`Vector512<T>`, `Vector256<T>`, AVX-512, ARM Neon) pair with direct `CUDA`, `Direct3D 12`, `Vulkan`, and `AMD HIP` compute paths.
- **Native AOT & Deterministic Memory:** Core engines target `<IsAotCompatible>true</IsAotCompatible>` with steady-state `0 B` heap allocation guarantees on hot paths.

---

## Navigation Hub

| Guide | What You Will Find | Best For |
| :--- | :--- | :--- |
| **[Your First 15 Minutes](GETTING_STARTED.md)** | Install `.NET 10`, pick a starting package, and run your first 10-line C# or notebook example | Newcomers starting from scratch |
| **[Repository Catalog](CATALOG.md)** | Directory of all 49 public Glacier repos plus workspace operational and verification modules | Exploring what exists |
| **[Python-to-Glacier Rosetta Stone](PYTHON_TO_GLACIER.md)** | Side-by-side mapping and code translations from 25+ Python libraries to Glacier C# | Python developers migrating |
| **[Package Decision Guide](DECISION_GUIDE.md)** | Flowcharts and comparison tables resolving overlapping libraries | Choosing the right package |
| **[Architecture Blueprint (Arc42)](ARCHITECTURE.md)** | Formal 12-section architecture (`DMC-GLACIER-ECOSYSTEM-040-001`) and C4 Mermaid models | Architects and contributors |
| **[End-to-End Use Cases](use-cases/README.md)** | Six multi-package architectures combining 4–8 Glacier libraries in-process | Designing production systems |
| **[4-Track Training & Labs](training/README.md)** | 4 tracks, 16 hands-on modules, and 10 guided `.glnb`/`.ipynb` labs for `Glacier.Notebook` | Onboarding engineers |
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
    P6["6. Security, Remote & PDF\nCodec · Shield · Remote · tinypdf"] --> ZC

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
| **1. Data, SQL, Storage & Search** | `Glacier.Polaris`, `Glacier.Sql`, `Glacier.Formats`, `Glacier.Storage`, `Glacier.Chrono`, `Glacier.Forge`, `Glacier.Grep`, `Glacier.DocTree`, `Glacier.Scrape` | Pandas, Polars, DuckDB, SQLite, Parquet, Ripgrep, BeautifulSoup, Scrapy |
| **2. Science, Classical ML & Vision** | `Glacier.Sci`, `Glacier.ML`, `Glacier.Vision`, `Glacier.Onnx`, `Glacier.Data` | SciPy, Scikit-Learn, OpenCV, ONNX Runtime, Keras DataLoaders |
| **3. Deep Learning & GPU Compute** | `Glacier.Tensor`, `Glacier.Gpu`, `Glacier.Compute`, `Glacier.Quant`, `Glacier.Tune`, `Glacier.Cluster`, `Glacier.Strix`, `Glacier.Inference`, `Glacier.Inference.Distributed` | PyTorch, CuPy, bitsandbytes, Unsloth/PEFT, Ray, llama.cpp |
| **4. Serving, Agents & GraphRAG** | `Glacier.Serve`, `Glacier.Cli`, `Glacier.Agent`, `Glacier.Rag`, `Glacier.Vector`, `Glacier.Graph`, `Glacier.MemEx`, `Glacier.Bundle`, `Glacier.Clavier`, `Glacier.Inkling2` | vLLM, Ollama, FastAPI, LangChain, ChromaDB, Neo4j |
| **5. Visualization, UIs & IDEs** | `Glacier.Plot`, `Glacier.StatsViz`, `Glacier.Graphics`, `Glacier.Media`, `Glacier.Desktop`, `Glacier.Mobile`, `Glacier.Windowing`, `Glacier.Game`, `Glacier.Studio`, `SpanCoder`, `Glacier.Notebook`, `Glacier.Showcase` | Matplotlib, Seaborn, Plotly, Jupyter, Tkinter/PyQt, VS Code |
| **6. Security, Remote & Reporting** | `Glacier.Codec`, `Glacier.Shield`, `Glacier.Remote`, `tinypdf-csharp` | Cryptography, PQC scanners, VNC/RDP bridges, ReportLab |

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
