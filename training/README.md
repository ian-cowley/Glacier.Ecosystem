# Glacier Ecosystem Training Curriculum

![Glacier 4-Track Training Roadmap](../assets/training_roadmap.jpg)

Work through a role-based learning track below. The curriculum spans **4 tracks, 16 hands-on module lessons**, and **10 guided interactive notebooks** (`.glnb` and `.ipynb`) built for **`Glacier.Notebook`**. Each module includes architecture diagrams, before-and-after code walkthroughs, debugging pitfalls, hands-on exercises with worked solutions, and self-checks. New to `.NET 10`? Start with [Your First 15 Minutes with Glacier](../GETTING_STARTED.md).

---

## 4-Track, 16-Module Hands-On Curriculum

### [Track 1: Python Data Scientist to Glacier C#](track_01_python_to_glacier.md)
*Target outcome: Replace Pandas, SciPy, Scikit-Learn, OpenCV, BeautifulSoup, and Jupyter in one weekend.*

| Module | Focus | Packages | Guided Lab |
| :--- | :--- | :--- | :--- |
| **[Module 1: DataFrames & Embedded SQL](track-01/module-01.md)** | Lazy scans, Arrow columns, T-SQL joins, Parquet/IPC | `Polaris`, `Sql`, `Formats` | [Lab 01](labs/01_polaris_and_sql_lab.glnb) |
| **[Module 2: Signal Processing, FFT & Stats](track-01/module-02.md)** | `FiltFilt`, `Fft.Forward`, Welch's t-test, `0 B` heap probes | `Sci` | [Lab 02](labs/02_sci_fft_and_stats_lab.glnb) |
| **[Module 3: Web Scraping & Classical Vision](track-01/module-03.md)** | SoA HTML5 DOM, CSS selectors, `ImageBuffer`, Sobel/Canny | `Scrape`, `Vision` | [Lab 03](labs/03_vision_and_scrape_lab.glnb) |
| **[Module 4: Time-Series, ML & Notebooks](track-01/module-04.md)** | `HotRingBuffer`, GBDT/K-Means, LTTB plots, `.ipynb` I/O | `Chrono`, `ML`, `Plot`, `Notebook` | [Lab 04](labs/04_full_stack_python_migration.ipynb) · [Lab 09](labs/09_ml_and_chrono_lab.glnb) |

### [Track 2: Enterprise AI, GraphRAG & Agents](track_02_enterprise_ai_rag.md)
*Target outcome: Build local grounded GraphRAG and autonomous MCP tool agents in one `.NET 10` process.*

| Module | Focus | Packages | Guided Lab |
| :--- | :--- | :--- | :--- |
| **[Module 1: Structural Chunking & HNSW Search](track-02/module-01.md)** | Heading-aware Markdown ASTs and SIMD vector indices | `DocTree`, `Vector` | [Lab 05](labs/05_graphrag_and_memex_lab.glnb) |
| **[Module 2: CSR Knowledge Graphs & Packing](track-02/module-02.md)** | Memory-mapped `.gcsr` traversal and token budgets | `Graph`, `Bundle` | [Lab 05](labs/05_graphrag_and_memex_lab.glnb) |
| **[Module 3: Episodic Memory & System-1 Routing](track-02/module-03.md)** | ACT-R temporal decay, PPR activation, conformal gates | `MemEx`, `Clavier` | [Lab 05](labs/05_graphrag_and_memex_lab.glnb) |
| **[Module 4: PagedAttention Serving & MCP Agents](track-02/module-04.md)** | OpenAI/KServe serving, GraphRAG facade, stdio MCP tools | `Serve`, `Rag`, `Agent` | — |

### [Track 3: Zero-Allocation Systems, SIMD & Bare-Metal GPU](track_03_zero_alloc_gpu.md)
*Target outcome: Write `0 B` SIMD kernels, PagedAttention serving loops, and multi-GPU pipelines.*

| Module | Focus | Packages | Guided Lab |
| :--- | :--- | :--- | :--- |
| **[Module 1: `Span<T>` Arenas & `0 B` Hot Paths](track-03/module-01.md)** | `stackalloc`, `ArrayPool<T>`, JIT warm-up, steady-state probes | `Sci`, `Scrape` | — |
| **[Module 2: `Vector512` / `Vector256` & Tail Parity](track-03/module-02.md)** | Runtime ISA dispatch and scalar tails (`n = 0..4096`) | `Sci`, `Vision` | — |
| **[Module 3: Autograd, Quantization & LoRA](track-03/module-03.md)** | `AutogradTape`, Hadamard + `Q8_0`/`Q4_K`, in-VRAM LoRA | `Tensor`, `Quant`, `Tune` | [Lab 06](labs/06_tensor_and_simd_gpu_lab.glnb) |
| **[Module 4: PagedAttention, GPU & Clusters](track-03/module-04.md)** | `PagedBlockPool`, CUDA/D3D12/Vulkan/HIP, `27:21` splits | `Inference`, `Serve`, `Gpu`, `Compute`, `Cluster` | [Lab 08](labs/08_inference_and_serve_lab.glnb) |

### [Track 4: Desktop UIs, Accessibility & 6-Pillar QA](track_04_glacier_uis_testing.md)
*Target outcome: Ship Matte Obsidian UIs with Help drawers, headless tests, Playwright E2E, and PQC audits.*

| Module | Focus | Packages | Guided Lab |
| :--- | :--- | :--- | :--- |
| **[Module 1: Brand Tokens, Crest & Help-First UX](track-04/module-01.md)** | `#0f1014`/`#06b6d4` tokens, WCAG AA, `HelpDrawer`, `Esc` | `Studio`, `Notebook`, `Desktop` | [Lab 07](labs/07_ui_quality_gates_lab.glnb) |
| **[Module 2: `bunit` & `[AvaloniaFact]` Testing](track-04/module-02.md)** | Headless component trees, retained grids, `90%+` coverage | `Studio`, `Notebook`, `SpanCoder`, `Desktop` | [Lab 07](labs/07_ui_quality_gates_lab.glnb) |
| **[Module 3: Chrome, Mojibake & A11y Audits](track-04/module-03.md)** | Placeholder, UTF-8, `#3b82f6`, `eval`, and ARIA scanners | `Studio`, `Desktop`, `Remote` | [Lab 07](labs/07_ui_quality_gates_lab.glnb) |
| **[Module 4: Live CDP E2E, Crypto & PQC Scans](track-04/module-04.md)** | Playwright viewports, `Aes256Gcm`/`MlKem1024Hqc256`, `Shield` | `Codec`, `Shield`, `Showcase` | [Lab 10](labs/10_codec_and_shield_lab.glnb) |

---

## Guided Interactive Lab Notebooks (10)

Open any lab inside **`Glacier.Notebook`** via **Import `.ipynb` / `.glnb`**. Labs `05`–`10` use a guided multi-cell format: explanation, runnable steps, **Your Turn: Exercise**, and **Verify Your Output**.

| Lab File | Format | Track | Covers |
| :--- | :---: | :---: | :--- |
| **[01. Polaris DataFrames & T-SQL](labs/01_polaris_and_sql_lab.glnb)** | `.glnb` | Track 1 | DataFrame construction, vectorized filters, and `Glacier.Sql` aggregations |
| **[02. SciPy-Class FFT & Statistics](labs/02_sci_fft_and_stats_lab.glnb)** | `.glnb` | Track 1 | Butterworth filtering, Radix-2 FFT, peak finding, and Welch's t-test |
| **[03. Scraping & Classical Computer Vision](labs/03_vision_and_scrape_lab.glnb)** | `.glnb` | Track 1 | CSS selector extraction paired with Sobel/Otsu edge and contour inspection |
| **[04. Full-Stack Python Migration](labs/04_full_stack_python_migration.ipynb)** | `.ipynb` v4.5 | Track 1 | End-to-end Jupyter-compatible C# lab combining `Polaris`, `Sci`, and `Plot` |
| **[05. GraphRAG & Episodic Memory](labs/05_graphrag_and_memex_lab.glnb)** | `.glnb` | Track 2 | `DocTree` parsing, `Graph`/`Vector` indexing, `Bundle` packing, and `MemEx` recall |
| **[06. Tensors, Quantization & GPU Dispatch](labs/06_tensor_and_simd_gpu_lab.glnb)** | `.glnb` | Track 3 | `Tensor` autograd, `Quant` Hadamard + `Q8_0` round-trip, and `Gpu` hardware probing |
| **[07. UI Chrome & Quality Gates](labs/07_ui_quality_gates_lab.glnb)** | `.glnb` | Track 4 | `Desktop` retained layout trees, `#0f1014`/`#06b6d4` chrome checks, and negative audit tests |
| **[08. PagedAttention Inference & Serving](labs/08_inference_and_serve_lab.glnb)** | `.glnb` | Track 3 | `Inference` sampling/diagnostics, `PagedBlockPool` KV blocks, and `Glacier.Serve` `ModelRegistry` |
| **[09. Chrono Ring Buffers & Tabular ML](labs/09_ml_and_chrono_lab.glnb)** | `.glnb` | Track 1 | `HotRingBuffer<T>` telemetry ingest, `FastGradientBoostedClassifier`, and zero-copy `Polaris` `FitKMeans` |
| **[10. Span Cryptography & PQC Audits](labs/10_codec_and_shield_lab.glnb)** | `.glnb` | Track 4 | `Aes256Gcm`, `Blake3Hasher`, `Lz4Codec`, `MlKem1024Hqc256`, and read-only `ShieldScanner.Scan` |

```powershell
# Launch Glacier.Notebook to run any lab interactively
dotnet run --project Glacier.Notebook/src/Glacier.Notebook.App/Glacier.Notebook.App.csproj -c Release
```
