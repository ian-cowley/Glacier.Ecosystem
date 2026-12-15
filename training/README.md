# Glacier Ecosystem Training Curriculum

![Glacier 4-Track Training Roadmap](../assets/training_roadmap.jpg)

Work through a role-based learning track below. The curriculum spans **4 tracks, 16 hands-on module lessons**, and **10 guided interactive notebooks** (`.glnb` and `.ipynb`) built for **`Glacier.Notebook`**. Each module includes architecture diagrams, before-and-after code walkthroughs, debugging pitfalls, hands-on exercises with worked solutions, and self-checks. New to `.NET 10`? Start with [Your First 15 Minutes with Glacier](../GETTING_STARTED.md).

---

## 4-Track, 16-Module Hands-On Curriculum

### [Track 1: Python Data Scientist to Glacier C#](track_01_python_to_glacier.md)
*Target outcome: Replace Pandas, SciPy, Scikit-Learn, OpenCV, BeautifulSoup, and Jupyter in one weekend.*

| Module | Focus | Packages | Guided Lab |
| :--- | :--- | :--- | :--- |
| **[Module 1: DataFrames & Embedded SQL](track-01/module-01.md)** | Lazy scans, Arrow columns, `Sql 2.0` CTEs/windows, Parquet v2 & `ARROW1` IPC | `Polaris`, `Sql` (`2.0`), `Formats` (`2.0`) | [Lab 01](labs/01_polaris_and_sql_lab.glnb) |
| **[Module 2: Signal Processing, FFT & Stats](track-01/module-02.md)** | `ButterworthLowPass`, `FiltFilt`, `Fft.Forward`, Welch's t-test, `0 B` heap probes | `Sci` | [Lab 02](labs/02_sci_fft_and_stats_lab.glnb) |
| **[Module 3: Web Scraping & Classical/GPU Vision](track-01/module-03.md)** | SoA DOM, readability/Markdown, `ImageBuffer`, GPU & neural CV | `Scrape` (`2.0`), `Vision` (`2.0`) | [Lab 03](labs/03_vision_and_scrape_lab.glnb) |
| **[Module 4: Time-Series, ML & Reactive Notebooks](track-01/module-04.md)** | `HotRingBuffer`, GBDT/TreeSHAP, OHLC/3D plots, Reactive DAG & widgets | `Chrono`, `ML` (`2.0`), `Plot` (`2.0`), `Notebook` (`2.0`) | [Lab 04](labs/04_full_stack_python_migration.ipynb) · [Lab 09](labs/09_ml_and_chrono_lab.glnb) |

### [Track 2: Enterprise AI, GraphRAG & Agents](track_02_enterprise_ai_rag.md)
*Target outcome: Build local grounded GraphRAG and autonomous MCP tool agents in one `.NET 10` process.*

| Module | Focus | Packages | Guided Lab |
| :--- | :--- | :--- | :--- |
| **[Module 1: Structural Chunking & Vector Search](track-02/module-01.md)** | Heading-aware Markdown ASTs, HNSW/Vamana/INT4, filtered ANN & GPU scans | `DocTree`, `Vector` (`2.0`) | [Lab 05](labs/05_graphrag_and_memex_lab.glnb) |
| **[Module 2: CSR Knowledge Graphs & Packing](track-02/module-02.md)** | Memory-mapped `.gcsr` traversal and token budgets | `Graph`, `Bundle` | [Lab 05](labs/05_graphrag_and_memex_lab.glnb) |
| **[Module 3: Episodic Memory & System-1 Routing](track-02/module-03.md)** | ACT-R temporal decay, PPR activation, conformal gates | `MemEx`, `Clavier` | [Lab 05](labs/05_graphrag_and_memex_lab.glnb) |
| **[Module 4: PagedAttention Serving & MCP Agents](track-02/module-04.md)** | OpenAI/KServe serving, GraphRAG facade, stdio MCP tools | `Serve`, `Rag`, `Agent` | [Lab 08](labs/08_inference_and_serve_lab.glnb) |

### [Track 3: Zero-Allocation Systems, SIMD & Bare-Metal GPU](track_03_zero_alloc_gpu.md)
*Target outcome: Write `0 B` SIMD kernels, FlashAttention autograd loops, and multi-vendor GPU pipelines.*

| Module | Focus | Packages | Guided Lab |
| :--- | :--- | :--- | :--- |
| **[Module 1: `Span<T>` Arenas & `0 B` Hot Paths](track-03/module-01.md)** | `stackalloc`, `ArrayPool<T>`, JIT warm-up, steady-state probes | `Sci`, `Scrape` (`2.0`) | — |
| **[Module 2: `Vector512` / `Vector256` & Tail Parity](track-03/module-02.md)** | Runtime ISA dispatch and scalar tails (`n = 0..4096`) | `Sci`, `Vision` (`2.0`) | — |
| **[Module 3: Autograd, FlashAttention, AMP & Quant](track-03/module-03.md)** | `FlashAttentionKernels`, `Half`/`BF16`, `CheckpointScope`, `Data` AMP/FSDP, `Q8_0`/`Q4_K` | `Tensor` (`2.0`), `Data` (`2.0`), `Onnx` (`2.0`), `Quant`, `Tune` | [Lab 06](labs/06_tensor_and_simd_gpu_lab.glnb) |
| **[Module 4: PagedAttention, Unified GPU & Clusters](track-03/module-04.md)** | `GpuBuffer<T>` (`CUDA`/`HIP COv5`/`Vulkan`/`D3D12`), `DeviceSync`, `PagedBlockPool`, `27:21` splits | `Inference`, `Serve`, `Gpu` (`2.0`), `Compute`, `Cluster` | [Lab 08](labs/08_inference_and_serve_lab.glnb) |

### [Track 4: Desktop UIs, Accessibility & 6-Pillar QA](track_04_glacier_uis_testing.md)
*Target outcome: Ship Matte Obsidian UIs with Help drawers, headless tests, Playwright E2E, and PQC audits.*

| Module | Focus | Packages | Guided Lab |
| :--- | :--- | :--- | :--- |
| **[Module 1: Brand Tokens, Crest & Help-First UX](track-04/module-01.md)** | `#0f1014`/`#06b6d4` tokens, WCAG AA, `HelpDrawer`, `Esc`, Notebook widgets | `Studio`, `Notebook` (`2.0`), `Desktop` (`2.0`) | [Lab 07](labs/07_ui_quality_gates_lab.glnb) |
| **[Module 2: `bunit` & `[AvaloniaFact]` Testing](track-04/module-02.md)** | Headless component trees, `IGpuSwapchain` / Flexbox / grids, `90%+` coverage | `Studio`, `Notebook` (`2.0`), `SpanCoder`, `Desktop` (`2.0`), `Mobile` (`2.0`) | [Lab 07](labs/07_ui_quality_gates_lab.glnb) |
| **[Module 3: Chrome, Mojibake & A11y Audits](track-04/module-03.md)** | Placeholder, UTF-8, `#3b82f6`, `eval`, and ARIA scanners | `Studio`, `Desktop` (`2.0`), `Remote` | [Lab 07](labs/07_ui_quality_gates_lab.glnb) |
| **[Module 4: Live CDP E2E, Crypto & PQC Scans](track-04/module-04.md)** | Playwright viewports, `Aes256Gcm`/`MlKem1024Hqc256`, `Shield` | `Codec`, `Shield`, `Showcase` | [Lab 10](labs/10_codec_and_shield_lab.glnb) |

---

## Guided Interactive Lab Notebooks (10)

Open any lab inside **`Glacier.Notebook`** via **Import `.ipynb` / `.glnb`**. Labs `05`–`10` use a guided multi-cell format: explanation, runnable steps, **Your Turn: Exercise**, and **Verify Your Output**.

| Lab File | Format | Track | Covers |
| :--- | :---: | :---: | :--- |
| **[01. Polaris DataFrames & T-SQL 2.0](labs/01_polaris_and_sql_lab.glnb)** | `.glnb` | Track 1 | `DataFrame` construction, vectorized filters, and `Glacier.Sql 2.0` CTEs + window functions |
| **[02. SciPy-Class FFT & Statistics](labs/02_sci_fft_and_stats_lab.glnb)** | `.glnb` | Track 1 | `ButterworthLowPass` filtering, Radix-2 FFT, peak finding, and Welch's t-test |
| **[03. Scraping & Classical Computer Vision 2.0](labs/03_vision_and_scrape_lab.glnb)** | `.glnb` | Track 1 | `Glacier.Scrape 2.0` selectors + RAG Markdown paired with `Glacier.Vision 2.0` Sobel & WebP |
| **[04. Full-Stack Python Migration](labs/04_full_stack_python_migration.ipynb)** | `.ipynb` v4.5 | Track 1 | End-to-end Jupyter-compatible C# lab combining `Polaris`, `Sci`, `Plot 2.0`, and `Sql 2.0` |
| **[05. GraphRAG & Episodic Memory](labs/05_graphrag_and_memex_lab.glnb)** | `.glnb` | Track 2 | `DocTree` parsing, `Graph`/`Vector 2.0` (`VamanaVectorIndex` + `SearchFiltered`), `Bundle`, and `MemEx` |
| **[06. Tensors, Quantization & Unified GPU](labs/06_tensor_and_simd_gpu_lab.glnb)** | `.glnb` | Track 3 | `Tensor 2.0` (`AutogradTape`, `CheckpointScope`), `Quant` Hadamard + `Q8_0`, and `Gpu 2.0` `GpuBuffer<T>` + `DeviceSync` |
| **[07. UI Chrome & Quality Gates](labs/07_ui_quality_gates_lab.glnb)** | `.glnb` | Track 4 | `Desktop 2.0` retained layout trees, `#0f1014`/`#06b6d4` chrome checks, and negative audit tests |
| **[08. PagedAttention Inference & Serving](labs/08_inference_and_serve_lab.glnb)** | `.glnb` | Track 3 | `Inference` sampling/diagnostics, `PagedBlockPool` KV blocks, and `Glacier.Serve` `ModelRegistry` |
| **[09. Chrono Ring Buffers & Tabular ML 2.0](labs/09_ml_and_chrono_lab.glnb)** | `.glnb` | Track 1 | `HotRingBuffer<T>` ingest, `FastGradientBoostedClassifier`, `0.0 B/op` `TreeShapExplainer`, and `FitKMeans` |
| **[10. Span Cryptography & PQC Audits](labs/10_codec_and_shield_lab.glnb)** | `.glnb` | Track 4 | `Aes256Gcm`, `Blake3Hasher`, `Lz4Codec`, `MlKem1024Hqc256`, and read-only `ShieldScanner.Scan` |

```powershell
# Launch Glacier.Notebook to run any lab interactively
dotnet run --project Glacier.Notebook/src/Glacier.Notebook.App/Glacier.Notebook.App.csproj -c Release
```
