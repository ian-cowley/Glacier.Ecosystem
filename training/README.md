# Glacier Ecosystem Training Curriculum

![Glacier 5-Track Training Roadmap](../assets/training_roadmap.jpg)

Work through a role-based learning track below. The curriculum spans **5 tracks, 20 hands-on module lessons**, and **14 guided interactive notebooks** (`.glnb` v2.0 and `.ipynb`) built for **`Glacier.Notebook`**. Each module includes architecture diagrams, before-and-after code walkthroughs, debugging pitfalls, hands-on exercises with worked solutions, and self-checks. New to `.NET 10`? Start with [Your First 15 Minutes with Glacier](../GETTING_STARTED.md).

---

## 5-Track, 20-Module Hands-On Curriculum

### [Track 1: Python Data Scientist to Glacier C#](track_01_python_to_glacier.md)
*Target outcome: Replace Pandas, SciPy, Scikit-Learn, OpenCV, BeautifulSoup, and Jupyter in one weekend.*

| Module | Focus | Packages | Guided Lab |
| :--- | :--- | :--- | :--- |
| **[Module 1: DataFrames & Embedded SQL](track-01/module-01.md)** | Lazy scans, Arrow columns, `Sql 2.0` CTEs/windows, Parquet v2 & `ARROW1` IPC | `Polaris`, `Sql` (`2.0`), `Formats` (`2.0`) | [Lab 01](labs/01_polaris_and_sql_lab.glnb) |
| **[Module 2: Signal Processing, FFT, Stats & Live Plots](track-01/module-02.md)** | `ButterworthLowPass`, `FiltFilt`, `Fft.Forward`, Welch's t-test, `SignalPlot.UpdateData`, `0 B` probes | `Sci`, `Plot` (`2.0`), `Formats` (`2.0`) | [Lab 02](labs/02_sci_fft_and_stats_lab.glnb) |
| **[Module 3: Web Scraping & Classical/GPU Vision](track-01/module-03.md)** | SoA DOM, readability/Markdown, `ImageBuffer`, GPU & neural CV | `Scrape` (`2.0`), `Vision` (`2.0`) | [Lab 03](labs/03_vision_and_scrape_lab.glnb) |
| **[Module 4: Time-Series, ML & Reactive Notebooks](track-01/module-04.md)** | `HotRingBuffer`, GBDT/TreeSHAP, OHLC/3D plots, Reactive DAG & widgets | `Chrono`, `ML` (`2.0`), `Plot` (`2.0`), `Notebook` (`2.0`) | [Lab 04](labs/04_full_stack_python_migration.ipynb) · [Lab 09](labs/09_ml_and_chrono_lab.glnb) |

### [Track 2: Enterprise AI, GraphRAG & Agents](track_02_enterprise_ai_rag.md)
*Target outcome: Build local grounded GraphRAG and autonomous MCP tool agents in one `.NET 10` process.*

| Module | Focus | Packages | Guided Lab |
| :--- | :--- | :--- | :--- |
| **[Module 1: Structural Chunking & Vector Search](track-02/module-01.md)** | Heading-aware Markdown ASTs, HNSW/Vamana/INT4, filtered ANN & GPU scans | `DocTree`, `Vector` (`2.0`) | [Lab 05](labs/05_graphrag_and_memex_lab.glnb) |
| **[Module 2: CSR Knowledge Graphs, Vamana Tombstones & Packing](track-02/module-02.md)** | Memory-mapped `.gcsr` traversal, `VamanaVectorIndex.Delete`, and token budgets | `Graph`, `Bundle`, `Vector` (`2.0`) | [Lab 05](labs/05_graphrag_and_memex_lab.glnb) |
| **[Module 3: Episodic Memory, Scrape Sanitization & System-1 Routing](track-02/module-03.md)** | ACT-R decay, PPR activation, `TextSanitizer`, conformal gates | `MemEx`, `Clavier`, `Scrape` (`2.0`) | [Lab 05](labs/05_graphrag_and_memex_lab.glnb) |
| **[Module 4: PagedAttention Serving, ONNX Predictors & MCP Agents](track-02/module-04.md)** | OpenAI/KServe serving, `Onnx 2.0` `ModelRegistry`, GraphRAG facade, stdio MCP tools | `Serve`, `Rag`, `Agent`, `Onnx` (`2.0`) | [Lab 08](labs/08_inference_and_serve_lab.glnb) |

### [Track 3: Zero-Allocation Systems, SIMD & Bare-Metal GPU](track_03_zero_alloc_gpu.md)
*Target outcome: Write `0 B` SIMD kernels, FlashAttention autograd loops, and multi-vendor GPU pipelines.*

| Module | Focus | Packages | Guided Lab |
| :--- | :--- | :--- | :--- |
| **[Module 1: `Span<T>` Arenas, `VisionArena` & `0 B` Hot Paths](track-03/module-01.md)** | `stackalloc`, `ArrayPool<T>`, `VisionArena`, JIT warm-up, steady-state probes | `Sci`, `Vision` (`2.0`) | — |
| **[Module 2: `Vector512` / `Vector256` & Tail Parity](track-03/module-02.md)** | Runtime ISA dispatch and scalar tails (`n = 0..4096`) | `Sci`, `Vision` (`2.0`), `Vector` (`2.0`) | — |
| **[Module 3: Autograd, FlashAttention, AMP & Quant](track-03/module-03.md)** | `FlashAttentionKernels`, `Half`/`BF16`, `CheckpointScope`, `Data` AMP/FSDP, `Q8_0`/`Q4_K` | `Tensor` (`2.0`), `Data` (`2.0`), `Onnx` (`2.0`), `Quant`, `Tune` | [Lab 06](labs/06_tensor_and_simd_gpu_lab.glnb) |
| **[Module 4: PagedAttention, Unified GPU & Clusters](track-03/module-04.md)** | `GpuBuffer<T>` (`CUDA`/`HIP COv5`/`Vulkan`/`D3D12`), `DeviceSync`, `PagedBlockPool`, `27:21` splits | `Inference`, `Serve`, `Gpu` (`2.0`), `Compute`, `Cluster` | [Lab 08](labs/08_inference_and_serve_lab.glnb) |

### [Track 4: Desktop UIs, Accessibility & 6-Pillar QA](track_04_glacier_uis_testing.md)
*Target outcome: Ship Matte Obsidian UIs with Help drawers, headless tests, Playwright E2E, and PQC audits.*

| Module | Focus | Packages | Guided Lab |
| :--- | :--- | :--- | :--- |
| **[Module 1: Brand Tokens, Crest & Help-First UX](track-04/module-01.md)** | `#0f1014`/`#06b6d4` tokens, WCAG AA, `HelpDrawer`, `Esc`, Notebook widgets | `Studio`, `Notebook` (`2.0`), `Desktop` (`2.0`) | [Lab 07](labs/07_ui_quality_gates_lab.glnb) |
| **[Module 2: `bunit`, `[AvaloniaFact]` & Headless Native UI](track-04/module-02.md)** | Headless component trees, `IGpuSwapchain` / Flexbox / grids, `HeadlessCompositor` | `Studio`, `Notebook` (`2.0`), `SpanCoder`, `Desktop` (`2.0`), `Mobile` (`2.0`) | [Lab 07](labs/07_ui_quality_gates_lab.glnb) · [Lab 13](labs/13_desktop_mobile_v2_layouts_lab.glnb) |
| **[Module 3: Chrome, Mojibake & A11y Audits](track-04/module-03.md)** | Placeholder, UTF-8, `#3b82f6`, `eval`, and ARIA scanners | `Studio`, `Notebook` (`2.0`), `Desktop` (`2.0`), `Remote` | [Lab 07](labs/07_ui_quality_gates_lab.glnb) |
| **[Module 4: Live CDP E2E, Crypto & PQC Scans](track-04/module-04.md)** | Playwright viewports, `Aes256Gcm`/`MlKem1024Hqc256`, `Shield` | `Codec`, `Shield`, `Showcase` | [Lab 10](labs/10_codec_and_shield_lab.glnb) |

### [Track 5: v2.0.0 Edge AI, Native UI & Real-Time Graphics](track_05_v2_edge_ui_graphics.md)
*Target outcome: Ship Native AOT Opset 21–23 inference, Flexbox/Grid native UIs, tile-compute graphics, and parallel ECS physics.*

| Module | Focus | Packages | Guided Lab |
| :--- | :--- | :--- | :--- |
| **[Module 1: `Glacier.Onnx 2.0` Runtime & GPU Partitioning](track-05/module-01.md)** | Opset 21–23, `ExecutionWorkspace` (`0 B`), `MatMulNBits`, honest `Glacier.Onnx.Gpu` | `Onnx` (`2.0`), `Onnx.Gpu` (`2.0`) | [Lab 11](labs/11_onnx_v2_and_vision_neural_lab.glnb) |
| **[Module 2: `Desktop 2.0` & `Mobile 2.0` Native UI](track-05/module-02.md)** | `IGpuSwapchain`, Flex/Grid, `OpenTypeShaper` + IME, `GestureArena`, `VirtualList`, `GlacierOnnxEdgeRunner` | `Desktop` (`2.0`), `Mobile` (`2.0`) | [Lab 13](labs/13_desktop_mobile_v2_layouts_lab.glnb) |
| **[Module 3: `Vision 2.0` & `Graphics 2.0` Pipelines](track-05/module-03.md)** | `Vision.Neural`, `Vision.Gpu`, `SvgGraphicsCanvas`, `GpuTileComputeRasterizer`, WebP/PNG/JPEG | `Vision` (`2.0`), `Graphics` (`2.0`) | [Lab 11](labs/11_onnx_v2_and_vision_neural_lab.glnb) · [Lab 14](labs/14_game_v2_ecs_physics_and_graphics_lab.glnb) |
| **[Module 4: `Game 2.0` ECS/Physics & `Data 2.0`/`Formats 2.0`](track-05/module-04.md)** | Parallel DAG ECS, BVH/XPBD/CCD, `GpuSpriteRenderer`, Parquet v2 Bloom pruning, AMP/FSDP `DataLoader` | `Game` (`2.0`), `Data` (`2.0`), `Formats` (`2.0`) | [Lab 12](labs/12_formats_v2_and_data_loader_lab.glnb) · [Lab 14](labs/14_game_v2_ecs_physics_and_graphics_lab.glnb) |

---

## Guided Interactive Lab Notebooks (14)

Open any lab inside **`Glacier.Notebook`** via **Import `.ipynb` / `.glnb`**. Labs `05`–`14` use a guided 8-cell format (`FormatVersion: "2.0"`, `ExecutionMode: "ReactiveDag"`): explanation, runnable steps, **Your Turn: Exercise**, and **Verify Your Output**.

| Lab File | Format | Track | Covers |
| :--- | :---: | :---: | :--- |
| **[01. Polaris DataFrames & T-SQL 2.0](labs/01_polaris_and_sql_lab.glnb)** | `.glnb` | Track 1 | `DataFrame` construction, reactive `Slider`, and `Glacier.Sql 2.0` CTEs + window functions |
| **[02. SciPy-Class FFT & Statistics](labs/02_sci_fft_and_stats_lab.glnb)** | `.glnb` | Track 1 | `ButterworthLowPass` filtering, Radix-2 FFT, peak finding, and Welch's t-test |
| **[03. Scraping & Classical Computer Vision 2.0](labs/03_vision_and_scrape_lab.glnb)** | `.glnb` | Track 1 | `Glacier.Scrape 2.0` selectors + RAG Markdown paired with `Glacier.Vision 2.0` Sobel & WebP |
| **[04. Full-Stack Python Migration](labs/04_full_stack_python_migration.ipynb)** | `.ipynb` v4.5 | Track 1 | End-to-end Jupyter-compatible C# lab combining `Polaris`, `Sci`, `Plot 2.0`, and `Sql 2.0` |
| **[05. GraphRAG & Episodic Memory](labs/05_graphrag_and_memex_lab.glnb)** | `.glnb` | Track 2 | `DocTree` parsing, `Graph`/`Vector 2.0` (`VamanaVectorIndex`), `Bundle`, and `MemEx` |
| **[06. Tensors, Quantization & Unified GPU](labs/06_tensor_and_simd_gpu_lab.glnb)** | `.glnb` | Track 3 | `Tensor 2.0` (`AutogradTape`, `CheckpointScope`), `Quant` Hadamard + `Q8_0`, and `Gpu 2.0` `GpuBuffer<T>` + `DeviceSync` |
| **[07. UI Chrome & Quality Gates](labs/07_ui_quality_gates_lab.glnb)** | `.glnb` | Track 4 | `Desktop 2.0` retained layout trees, `#0f1014`/`#06b6d4` chrome checks, and negative audit tests |
| **[08. PagedAttention Inference & Serving](labs/08_inference_and_serve_lab.glnb)** | `.glnb` | Track 3 | `Inference` sampling/diagnostics, `PagedBlockPool` KV blocks, and `Glacier.Serve` `ModelRegistry` |
| **[09. Chrono Ring Buffers & Tabular ML 2.0](labs/09_ml_and_chrono_lab.glnb)** | `.glnb` | Track 1 | `HotRingBuffer<T>` ingest, `FastGradientBoostedClassifier`, `0.0 B/op` `TreeShapExplainer`, and `FitKMeans` |
| **[10. Span Cryptography & PQC Audits](labs/10_codec_and_shield_lab.glnb)** | `.glnb` | Track 4 | `Aes256Gcm`, `Blake3Hasher`, `Lz4Codec`, `MlKem1024Hqc256`, and read-only `ShieldScanner.Scan` |
| **[11. Onnx 2.0 (`0 B`) & Vision.Neural](labs/11_onnx_v2_and_vision_neural_lab.glnb)** | `.glnb` | Track 5 | `GraphSession`, `ExecutionWorkspace` (`0 B`), `MatMulNBits` INT4, `RMSNormalization`, `ImageEmbedder`, and honest `Glacier.Onnx.Gpu` gating |
| **[12. Formats 2.0 & Data 2.0 Loaders](labs/12_formats_v2_and_data_loader_lab.glnb)** | `.glnb` | Track 5 | Parquet v2 (`Zstd`, Bloom pruning), `ARROW1` IPC, `ShardedParquetDataset`, `AsyncPrefetchDataLoader`, `BFloat16` AMP, and `GradScaler` overflow backoff |
| **[13. Desktop 2.0 & Mobile 2.0 Layouts](labs/13_desktop_mobile_v2_layouts_lab.glnb)** | `.glnb` | Track 5 | `GridPanel` + `FlexRow` + `VirtualDataGrid` (`HeadlessWindowRenderer`), `GestureArena` tap vs. pan, `SafeAreaView`, and `0 B` `GlacierOnnxEdgeRunner` |
| **[14. Game 2.0 ECS/Physics & Graphics 2.0](labs/14_game_v2_ecs_physics_and_graphics_lab.glnb)** | `.glnb` | Track 5 | `World` ECS, `XpbdSolver2D` + swept CCD, `DynamicBvh2D`, `AudioMixer`, `GlacierGraphicsGameRenderer`, `SvgGraphicsCanvas`, `TileComputeRasterizer`, and lossless WebP |

```powershell
# Launch Glacier.Notebook to run any lab interactively
dotnet run --project Glacier.Notebook/src/Glacier.Notebook.App/Glacier.Notebook.App.csproj -c Release
```
