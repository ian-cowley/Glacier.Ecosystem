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
- **Bare-Metal Multi-Vendor GPU & NPU Fabric:** SIMD kernels (`Vector512<T>`, `Vector256<T>`, AVX-512, AVX-VNNI, ARM64 NEON `AdvSimd.Arm64`) pair with unified `Glacier.Gpu v2.1.0` compute paths across NVIDIA CUDA PTX, AMD ROCm/HIP 7-arch COv5 `.hsaco` (`gfx1100`/`gfx1150`/`gfx1200`/`gfx1201`/`gfx90a`/`gfx942`/`gfx950` WMMA & MFMA), Vulkan 1.3 SPIR-V, Direct3D 12 / DirectML, Apple Silicon M6 Metal 4 (`MTLGPUFamilyApple11` Neural Accelerators, zero-copy `MTLStorageModeShared` UMA), and AMD XDNA 2 NPUs (`XdnaNpuDriver` XRT / `amdxdna` + `FastFlowLM v1.0.17` sidecar).
- **Native AOT & Deterministic Memory:** Core engines target `<IsAotCompatible>true</IsAotCompatible>` with `<EnableTrimAnalyzer>true</EnableTrimAnalyzer>` and `<EnableAotAnalyzer>true</EnableAotAnalyzer>`, enforcing steady-state `0 B` heap allocation guarantees on hot paths.

---

## Performance at a Glance (One Line Per Machine)

All figures below are physically measured in `Release` mode across the 5-machine hardware fleet plus the Ryzen AI 9 HX 370 XDNA 2 NPU. Lower is faster for `TTFT`, completion seconds, and filter latency (`ms`); higher is faster for `tok/s`, `GB/s`, and `TFLOPS`.

![Glacier Fleet Performance at a Glance](assets/fleet-at-a-glance.svg)

| Machine & Accelerator | Local LLM (`Model`) | First Token (`TTFT`) | Typing (`tok/s`) | Task Complete | 10M-Row Filter | AES-256-GCM Encrypt | GPU GEMM `1024³` |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| **Host Laptop** *(HX 370 + RTX 4060 8 GB, Win11)* | `Qwen3-4B` (`Q4_K_M`, CUDA) | **`56.0 ms`** | **`85.9 tok/s`** | **`1.55 s`** *(`128` tok)* | `2.02 ms` | `6.73 GB/s` *(`1 MB`)* | **`7.69 TFLOPS`** |
| **Beast Desktop** *(R5 5500 + RTX 3060 12 GB, Win11)* | `Qwen3-4B` / `TwIL-8B` / `Bonsai-27B` | `90–141 ms` | **`71.0`** / `48.2` / `59.4` | `3.23 s` *(`128`t `8B`)* | `3.50 ms` | `3.15 GB/s` *(`1 MB`)* | `3.56 TFLOPS` |
| **Apple M6** *(12C ARM64 + Metal 4 `Apple11`, 32 GiB UMA)* | `Qwen3-4B` (`Q4_K_M`, Metal 4) | `237.3 ms` | **`45.6 tok/s`** | **`3.05 s`** *(`128` tok)* | **`1.18 ms`** | **`61.9 GB/s`** *(`16 MiB`)* / **`42.3`** *(`1 MB`)* | `3.55 TFLOPS` *(`16.9` FP16 `2K`)* |
| **EVO-X1** *(HX 370 + Radeon 890M 64 GB, Fedora 45)* | `Qwen3.6-35B-A3B` (`Q4_K_M` MTP-3, Vk) | `239.1 ms` | **`43.4 tok/s`** | `403.3 s` *(30-task V2)* | `1.84 ms` | `6.49 GB/s` *(`1 MB`)* | `3.61 TFLOPS` *(`9.36` FP16 HIP)* |
| **AMD XDNA 2 NPU** *(HX 370 Win11 & Fedora 45, `flm 1.0.17`)* | `bonsai:8b` (`Q1_0`) · `qwen3:0.6b` | `322.8 ms` | **`39.2`** · **`101.4 tok/s`** | `41.4 ms` *(`256d` emb)* | — *(NPU sidecar)* | — *(NPU sidecar)* | `8x6` AIE2P tiles |
| **MinisForum64** *(6900HX + Radeon 680M 64 GB, Win11)* | `Qwen3.5-35B-A3B` (Vk) · `Qwen3-4B` | `130.8 tok/s pp` | **`24.4`** · `20.0 tok/s` | `441.9 s` *(12-task V3)* | `2.74 ms` | `3.71 GB/s` *(`1 MB`)* | `1.20 TFLOPS` |

See [APPLE_SILICON_M6_BENCHMARKS.md](APPLE_SILICON_M6_BENCHMARKS.md) for the full 81-benchmark Metal 4 and ARM64 NEON breakdown.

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
