# Glacier Ecosystem Catalog (47 Active Public Repositories: 46 Library & App Repositories + Glacier.Ecosystem Hub)

Every active, non-archived public repository under [`github.com/ian-cowley`](https://github.com/ian-cowley) in the Glacier platform (**47 active public repositories**: 46 library and app repositories across six pillars plus this [`Glacier.Ecosystem`](https://github.com/ian-cowley/Glacier.Ecosystem) hub).

> [!NOTE]
> All repositories target **.NET 10** (`net10.0`) unless noted otherwise (`Glacier.Engine`, formerly `Glacier.Strix`, targets bare-metal C++20 / Vulkan 1.4 on AMD Strix Point). Sixteen repositories across six pillars ship `v2.0+` releases with `<EnableTrimAnalyzer>true</EnableTrimAnalyzer>`, `<EnableAotAnalyzer>true</EnableAotAnalyzer>` hardening, and dedicated `docs/tutorials/02_v2_deep_dive.md` guides. On `2026-12-21`, 22 repositories shipped NuGet releases adding hardware-verified **Apple Silicon M6 Metal 4 (`MTLGPUFamilyApple11`)** and **ARM64 NEON (`AdvSimd.Arm64`)** paths; see [APPLE_SILICON_M6_BENCHMARKS.md](APPLE_SILICON_M6_BENCHMARKS.md).

---

## Pillar 1: DataFrames, SQL, Storage & Search (10)

![Pillar 1: Data, SQL, Storage & Search](assets/pillar_01_data.jpg)

| Repository | Version | Tier | Purpose |
| :--- | :---: | :---: | :--- |
| **[Glacier.Polaris](https://github.com/ian-cowley/Glacier.Polaris)** | `v1.2.11` | 0 | Strongly-typed, SIMD-accelerated columnar DataFrame and lazy query engine inspired by Polars. |
| **[Glacier.Sql](https://github.com/ian-cowley/Glacier.Sql)** | **`v2.0.0`** | 1 | Embedded transactional T-SQL engine over `Glacier.Polaris` with `WITH [RECURSIVE]` CTEs, window functions (`OVER`), `UNION`/`INTERSECT`/`EXCEPT`, range joins, direct Parquet/CSV/IPC file queries, prepared statements, CRC32 WAL, and `Glacier.Sql.Host` MCP server. |
| **[Glacier.Formats](https://github.com/ian-cowley/Glacier.Formats)** | **`v2.1.0`** | 0 | Zero-reflection Apache Parquet v1 & v2 (`DATA_PAGE_V2`, `Zstd`, `Lz4Raw`, `DeltaBinaryPacked`, `ByteStreamSplit`, nested `Struct`/`List`/`Map`, page index & Split Block Bloom filter pruning), standard Arrow FlatBuffers IPC (`ARROW1`) + Compact IPC v2, FastLanes 64-bit SIMD bit-unpacking, hardware `Crc32c`/`XxHash64`, and ARM64 NEON (`AdvSimd.Arm64`) codecs. |
| **[Glacier.Storage](https://github.com/ian-cowley/Glacier.Storage)** | `v1.3.0` | 0 | Managed embedded storage kernel (`e_sqlite3`-free) with Clock-Pro buffer pool, ALP floats, ACID WAL, and ARM64 NEON (`AdvSimd.Arm64`) `FastLanesBitUnpacker` paths. |
| **[Glacier.Chrono](https://github.com/ian-cowley/Glacier.Chrono)** | `v1.x` | 0 | Lock-free in-process time-series engine using Gorilla XOR compression and zone-map pruning. |
| **[Glacier.Forge](https://github.com/ian-cowley/Glacier.Forge)** | `v1.x` | 4 | Native AOT JSONL validator and bulk loader for SQL Server and PostgreSQL with web cockpit. |
| **[Glacier.Grep](https://github.com/ian-cowley/Glacier.Grep)** | `v1.x` | 1 | SIMD-accelerated UTF-8 file search CLI and Native AOT MCP server honoring `.gitignore` rules. |
| **[Glacier.DocTree](https://github.com/ian-cowley/Glacier.DocTree)** | `v1.x` | 0 | Hierarchical Markdown AST parser and structural chunker preserving headings, lists, and code blocks. |
| **[Glacier.Scrape](https://github.com/ian-cowley/Glacier.Scrape)** | **`v2.0.0`** | 1 / 4 | Zero-alloc `Span` HTML5 tokenizer, SoA DOM, CSS selectors, readability `ContentExtractor`, RAG-ready `HtmlToMarkdownConverter`, XXE-safe `SitemapParser`/`FeedParser`, resumable `GLSF` `PersistentCrawlFrontier` + `UrlBloomFilter`, `TextSanitizer`, optional `CdpPageRenderer`, `glacier-scrape` CLI, and Scrape Inspector UI. |
| **[Glacier.Pdf](https://github.com/ian-cowley/Glacier.Pdf)** | `v1.x` | 4 | Pure C# PDF/HTML text reader, corrupt-`/ToUnicode` visual glyph recovery (AVX-512 GEMM), stealth-text sanitization, and `glacier-pdf` CLI. |

---

## Pillar 2: Scientific Computing, Classical ML & Computer Vision (5)

![Pillar 2: Scientific Computing, ML & Vision](assets/pillar_02_science.jpg)

| Repository | Version | Tier | Purpose |
| :--- | :---: | :---: | :--- |
| **[Glacier.Sci](https://github.com/ian-cowley/Glacier.Sci)** | `v1.1.0` | 2 | Zero-alloc SIMD (incl. ARM64 NEON `AdvSimd.Arm64` `CsrMatrix.Multiply`) scientific computing: FFT, filters, distributions, hypothesis tests, optimization, ODEs, splines, sparse solvers. |
| **[Glacier.ML](https://github.com/ian-cowley/Glacier.ML)** | **`v2.1.0`** | 2 | SIMD and multi-GPU (`Glacier.Gpu 2.1.0` CUDA PTX, AMD ROCm/HIP COv5 `.hsaco`, Apple Metal 4 `Apple11`, `DualGpu`) classical ML: histogram GBDT (GOSS, EFB, Fisher categorical splits, symmetric trees, learned `NaN`), `0.0 B/op` `LinearTreeSHAP`, `ElasticNetRegression`, `MlPipeline<TModel>`, `HalvingSearchCV`/`BayesianTpeSearch`, `Hdbscan`, `Extended IsolationForest`, `RandomizedPCA`, `Umap`, `TSne`, and `KMeans` over `Glacier.Polaris`. |
| **[Glacier.Vision](https://github.com/ian-cowley/Glacier.Vision)** | **`v2.1.0`** | 2 / 4 | Pure C# + multi-vendor GPU (`Glacier.Vision.Gpu`: CUDA, ROCm/HIP, Vulkan, D3D12, Apple Metal 4 `Apple11`) classical & neural CV (`Glacier.Vision.Neural` over `Glacier.Onnx 2.1.0`: YOLO/RT-DETR, SAM2/YOLO-Seg, DINOv2/CLIP, Depth Anything V2, RAFT, PaddleOCR), 3D calibration/PnP/StereoSGBM, DIS/Farneback optical flow, PNG/JPEG/WebP, `Glacier.Vision.Video`, and `Glacier Vision Studio`. |
| **[Glacier.Onnx](https://github.com/ian-cowley/Glacier.Onnx)** | **`v2.1.0`** | 0 | Pure C# Opset 21–23 parser/converter (`GraphOptimizer` fusion/folding, `MemoryMappedTensorStore`, AVX-512F/AVX-VNNI) and `0 B` steady-state `ExecutionWorkspace` (`MatMulNBits` INT4, tiled `GroupQueryAttention`) plus multi-vendor `Glacier.Onnx.Gpu` (CUDA, ROCm/HIP, Vulkan, DirectML/D3D12, Apple Metal 4 `Apple11`). |
| **[Glacier.Data](https://github.com/ian-cowley/Glacier.Data)** | **`v2.0.0`** | 3 | Native AOT data pipeline (`PinnedBatchMemoryPool`, `ShardedParquetDataset` with v2 Bloom/page pruning, POSIX `WebDataset` tar shards, pure C# JPEG/WebP/PNG `ImageCodec`), `GlacierModel` training (`AmpContext` `FP16`/`BF16`, `GradScaler`, `CheckpointScope`), DDP/`ZeroShardedCoordinator`/`FsdpShardGroup`, `DistributedCheckpointer`, and TensorBoard `.tfevents`. |

---

## Pillar 3: Deep Learning, Bare-Metal GPU & Distributed Compute (8)

![Pillar 3: Tensors, Bare-Metal GPU & Distributed Compute](assets/pillar_03_gpu.jpg)

| Repository | Version | Tier | Purpose |
| :--- | :---: | :---: | :--- |
| **[Glacier.Tensor](https://github.com/ian-cowley/Glacier.Tensor)** | **`v2.1.0`** | 2 | N-dimensional strided tensor (`NativeMemoryBlock<T>`), reverse-mode `AutogradTape` with `CheckpointScope` & slab reuse, fused `FlashAttentionKernels`, native `Half`/`BFloat16` GEMM, Ozaki-II FP64, vision/sequence/attention layers, `.safetensors`/ONNX export, and unified `DeviceResidentTensor<T>` across CUDA, ROCm/HIP COv5, Vulkan 1.3, D3D12, and Apple Metal 4 (`Apple11`). |
| **[Glacier.Gpu](https://github.com/ian-cowley/Glacier.Gpu)** | **`v2.1.0`** | 1 | Heterogeneous bare-metal GPU execution & unified memory (`GpuBuffer<T>` with `GpuBackendKind`, `GpuBufferPool<T>`, `PinnedHostBuffer<T>`, `DeviceSync`, `HsacoBundle` COv5 parser/validator, `CudaGraphExecutor`, `PersistentRingBuffer`, `AmdRdnaEngine`, `VulkanMegaArena` + BDA, `D3D12ComputeEngine` + `D3D12TransferContext`, `DirectMlGraphDelegate`, Apple Metal 4 `Apple11` UMA verified on M6). |
| **[Glacier.Compute](https://github.com/ian-cowley/Glacier.Compute)** | `v1.x` | 1 | Pure C# SSA graph compiler, shader bytecode assembler (PTX, SPIR-V, DXIL), VRAM arena, and Ring AllReduce. |
| **[Glacier.Quant](https://github.com/ian-cowley/Glacier.Quant)** | `v1.7.0` | 2 | SIMD (AVX-512/AVX2 + ARM64 NEON `AdvSimd.Arm64`) and GPU quantization (`Q4_K_M`, `Q8_0`, `FP8`, 1-bit, `HTQ2`/`HTQ3`, `NariQ`), `AWQ`/`GPTQ`/`imatrix` calibration, Hadamard rotation, and GGUF/Safetensors writers. |
| **[Glacier.Tune](https://github.com/ian-cowley/Glacier.Tune)** | `v1.10.0` | 2 | Pure C# LoRA/QLoRA fine-tuning (CUDA, ROCm/HIP, Apple Metal 4 `Apple11`), Direct Preference Optimization (DPO), and GGUF adapter merging. |
| **[Glacier.Cluster](https://github.com/ian-cowley/Glacier.Cluster)** | `v1.5.0` | 3 | Distributed DAG scheduler, zero-copy Arrow IPC shuffle bus, Ring AllReduce collective runtime, and ARM64 NEON (`AdvSimd.Arm64`) quantization kernels. |
| **[Glacier.Engine](https://github.com/ian-cowley/Glacier.Engine)** | `v1.x` | 3 | Bare-metal C++20 + Vulkan 1.4 RADV + Zen 5 AVX-512 MoE engine tuned for AMD Strix Point APUs (formerly `Glacier.Strix`). |
| **[Glacier.Inference](https://github.com/ian-cowley/Glacier.Inference)** | `v1.16.0` | 3 | Pure C# LLM and MoE inference runtime with GGUF mmap, speculative decoding, PagedAttention, and CUDA/HIP/Vulkan/Apple Metal 4 (`Apple11`) backends. |

---

## Pillar 4: LLM Serving, Agents, GraphRAG & Memory (10)

![Pillar 4: LLM Serving, Agents & GraphRAG](assets/pillar_04_agents.jpg)

| Repository | Version | Tier | Purpose |
| :--- | :---: | :---: | :--- |
| **[Glacier.Serve](https://github.com/ian-cowley/Glacier.Serve)** | `v1.12.0` | 3 | Native AOT SIMD HTTP server with continuous LLM batching, OpenAI, and KServe v2 endpoints. |
| **[Glacier.Cli](https://github.com/ian-cowley/Glacier.Cli)** | `v1.x` | 4 | Unified `glacier` CLI for local GGUF inference, LoRA tuning, GraphRAG, PagedAttention serving, and audits. |
| **[Glacier.Agent](https://github.com/ian-cowley/Glacier.Agent)** | `v1.12.0` | 4 | Autonomous agent runtime with OS sandbox (Windows Job Objects, Linux `clone3`, macOS Seatbelt SBPL via `libglacier_sandbox.dylib`), SIMD radix-trie tokenizer, HNSW index, and MCP transport. |
| **[Glacier.Rag](https://github.com/ian-cowley/Glacier.Rag)** | `v1.x` | 2 | In-process GraphRAG unifying dense vector retrieval, CSR entity graph traversal, and LLM sessions. |
| **[Glacier.Vector](https://github.com/ian-cowley/Glacier.Vector)** | **`v2.1.0`** | 1 | Embedded AVX-512/AVX2 & heterogeneous GPU (`Glacier.Gpu 2.1.0` CUDA, ROCm/HIP COv5, Vulkan 1.3, Apple Metal 4 `Apple11`, `DualGpu`) similarity engine with exact scan, `HnswVectorIndex`, `VamanaVectorIndex` (DiskANN), `IvfPqIndex` (`TrainEMeans`), `CsvSvdMipsIndex`, `Int4QuantizedIndex`, `SearchFiltered`, online soft-delete + `Compact()`, MMF/paged storage, and `Glacier.Vector.Host` MCP server. |
| **[Glacier.Graph](https://github.com/ian-cowley/Glacier.Graph)** | `v1.x` | 1 | Zero-allocation Forward Star CSR graph database and traversal engine with memory-mapped `.gcsr` files. |
| **[Glacier.MemEx](https://github.com/ian-cowley/Glacier.MemEx)** | `v1.6.3` | 2 | Episodic agent memory combining temporal decay, binary/FP32 recall, PPR graph activation, and knapsack packing. |
| **[Glacier.Bundle](https://github.com/ian-cowley/Glacier.Bundle)** | `v1.x` | 1 | Token-budgeted prompt compiler synthesizing `Polaris`, `Vector`, `Graph`, and `DocTree` slices. |
| **[Glacier.Clavier](https://github.com/ian-cowley/Glacier.Clavier)** | `v1.3.0` | 2 | Non-autoregressive System-1 decision engine (`Choice`, `Noul`, `Score`) with conformal confidence gating and ARM64 NEON (`AdvSimd.Arm64`) SIMD kernels. |
| **[Glacier.Inkling2](https://github.com/ian-cowley/Glacier.Inkling2)** | `v1.x` | 3 | Looped-MoE inference optimization stack with selective loop-gate LoRA and 256K unified-memory context. |

---

## Pillar 5: Visualization, Media, Desktop, Mobile & IDEs (10)

![Pillar 5: Visualization, Media, Desktop & IDEs](assets/pillar_05_ui.jpg)

| Repository | Version | Tier | Purpose |
| :--- | :---: | :---: | :--- |
| **[Glacier.Plot](https://github.com/ian-cowley/Glacier.Plot)** | **`v2.1.0`** | 4 | Multi-GPU & SIMD 2D/3D charting engine (`SignalPlot`, `OhlcPlot`, `CandlestickPlot`, `ContourPlot`, `Surface3DPlot`, `Chart` grammar) with `LttbKernels`/`MinMaxKernels` over CUDA/ROCm HIP/Vulkan/Apple Metal 4 (`Apple11`), interactive `Pan`/`ZoomAt`/`HitTest`/`Figure.Version`, and PNG/JPEG/WebP/SVG/`TileComputePlotCanvas` exports via `Glacier.Graphics 2.1.0`. |
| **[Glacier.Graphics](https://github.com/ian-cowley/Glacier.Graphics)** | **`v2.1.0`** | 4 | Pure managed 2D vector path engine, SIMD (incl. ARM64 NEON `AdvSimd.Arm64`) scanline & `VectorCommandBuffer`/`GpuTileComputeRasterizer` (SPIR-V 1.3 & WGSL), `OpenTypeShaper` (`kern`/`GPOS`/`GSUB`), WOFF1/2 + `AdobeGlyphList`, full RFC 2083 PNG, baseline JPEG, lossless WebP (`VP8L`), `SvgGraphicsCanvas`, and PDF 1.7 export. |
| **[Glacier.Media](https://github.com/ian-cowley/Glacier.Media)** | `v1.3.0` | 3 | Generative audio, image, and video engine (FLUX.1 DiT, Wan 2.1, Kokoro/KittenTTS, Whisper STT) with ARM64 NEON (`AdvSimd.Arm64`) pixel and PNG filter kernels. |
| **[Glacier.Desktop](https://github.com/ian-cowley/Glacier.Desktop)** | **`v2.0.0`** | 4 | Native AOT retained-mode UI engine with dual-path `IGpuSwapchain` (`D3D12Swapchain` + DirectComposition `Present1` + `scRGB FP16`/`HDR10`, `VulkanSwapchain`, hardware-gated `MetalSwapchain`), Taffy-grade Flexbox & Grid (`0 B` `LayoutCache`, AVX-512 Kogge-Stone), `OpenTypeShaper` + IME, widget kit, `PerMonitorV2` DPI, `1M`-row `VirtualDataGrid`, and windowing/audio HAL. |
| **[Glacier.Mobile](https://github.com/ian-cowley/Glacier.Mobile)** | **`v2.0.0`** | 4 | Native AOT mobile UI tree (`FlexLayout`, `GridLayout`, `SafeAreaView`, `VirtualList`, `TextInput` + IME, `SemanticsTree` TalkBack/VoiceOver), 32B SPSC `TouchRingBuffer` + `GestureArena` + SIMD springs, `VulkanMobileSwapchain` (`VK_KHR_swapchain` + `GRContext.CreateVulkan`), hardware-gated `MetalMobileSwapchain`, 120Hz `IFramePacer`, and `GlacierOnnxEdgeRunner` (`Glacier.Onnx 2.0.0`). |
| **[Glacier.Game](https://github.com/ian-cowley/Glacier.Game)** | **`v2.1.0`** | 4 | Native AOT 2D/3D parallel archetype ECS (`256`-component masks, `SystemScheduler` DAG, `EntityCommandBuffer`, change detection), SAH `DynamicBvh2D`/`3D`, swept CCD + XPBD 2D/3D physics, D3D12/Vulkan `GpuSpriteRenderer`, SIMD spatial audio, animation/tilemaps/hot-reload, and `GpuGameBridge` (CUDA/ROCm HIP/Vulkan/Apple Metal 4 `Apple11`) + `DeviceResidentTensor<float>` interop. |
| **[Glacier.Studio](https://github.com/ian-cowley/Glacier.Studio)** | `v1.x` | 4 | Photino.Blazor desktop AI coding IDE, AST workspace graph, and distributed GPU cluster cockpit. |
| **[SpanCoder](https://github.com/ian-cowley/SpanCoder)** | `v1.x` | 4 | Multi-process Avalonia 11 code editor and IDE isolating UI, text buffers, AI tools, and extensions (`Glacier.SpanCoder` locally). |
| **[Glacier.Notebook](https://github.com/ian-cowley/Glacier.Notebook)** | **`v2.0.0`** | 4 | Persistent Roslyn C# + `Glacier.Sql 2.0` + Markdown interactive notebook IDE (`Glacier.Notebook.Core` + `App`) with Reactive Cell Dependency DAG (`CellDependencyAnalyzer`, `DAG0001`, opt-in `Linear`), Roslyn IntelliSense/QuickInfo/diagnostics, two-way widgets (`Slider`, `Dropdown`, `Toggle`, `TextInput`), `Plot`/`Vision`/`ML`/`Onnx`/`Scrape` `2.0.0` integrations, and `.glnb`/`.ipynb` v4.5 support. |
| **[Glacier.Showcase](https://github.com/ian-cowley/Glacier.Showcase)** | `v1.x` | 4 | Blazor Web Mission Control dashboard demonstrating 15+ Glacier libraries and live CPU/GPU telemetry. |

---

## Pillar 6: Security, Cryptography & Remote Operations (3)

![Pillar 6: Security, Cryptography & Remote Operations](assets/pillar_06_security.jpg)

| Repository | Version | Tier | Purpose |
| :--- | :---: | :---: | :--- |
| **[Glacier.Codec](https://github.com/ian-cowley/Glacier.Codec)** | `v1.8.0` | 1 | Hardware-accelerated crypto and compression (BLAKE3, SHA-256, AES-GCM, Argon2id, ML-KEM, Zstd, LZ4) over `Span<byte>` with CUDA, HIP, Metal 4 (`Apple11`), `Aes.Arm64`, and 2-`PMULL` Montgomery GHASH paths. |
| **[Glacier.Shield](https://github.com/ian-cowley/Glacier.Shield)** | `v1.x` | 4 | Read-only Native AOT post-quantum cryptography (`glacier-pqc`) TLS/SSH scanner and migration advisor. |
| **[Glacier.Remote](https://github.com/ian-cowley/Glacier.Remote)** | `v1.x` | 4 | Zero-allocation P2P LAN remote desktop engine (DXGI/NVENC on Windows, PipeWire/uinput on Linux, Avalonia UI). |
