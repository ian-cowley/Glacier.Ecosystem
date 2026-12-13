# Glacier Ecosystem Catalog (49 Public Repositories + Companion Workspace Modules)

Every public repository under [`github.com/ian-cowley`](https://github.com/ian-cowley) organized by pillar and dependency tier, alongside companion operational, research, and verification modules in the local Glacier workspace.

> [!NOTE]
> All repositories target **.NET 10** (`net10.0`) unless noted otherwise (`Glacier.Strix` targets bare-metal C++20 / Vulkan 1.4 on AMD Strix Point; `Glacier.Video` runs Remotion on TypeScript/React).

---

## Pillar 1: DataFrames, SQL, Storage & Search (9)

![Pillar 1: Data, SQL, Storage & Search](assets/pillar_01_data.jpg)

| Repository | Tier | Purpose |
| :--- | :---: | :--- |
| **[Glacier.Polaris](https://github.com/ian-cowley/Glacier.Polaris)** | 0 | Strongly-typed, SIMD-accelerated columnar DataFrame and lazy query engine inspired by Polars. |
| **[Glacier.Sql](https://github.com/ian-cowley/Glacier.Sql)** | 1 | Embedded transactional T-SQL query engine over `Glacier.Polaris` with CRC32 WAL and MCP host. |
| **[Glacier.Formats](https://github.com/ian-cowley/Glacier.Formats)** | 0 | Zero-dependency Apache Arrow IPC and vectorized Parquet v1 columnar codecs with Snappy and CRC-32C. |
| **[Glacier.Storage](https://github.com/ian-cowley/Glacier.Storage)** | 0 | Managed embedded storage kernel (`e_sqlite3`-free) with Clock-Pro buffer pool, ALP floats, and ACID WAL. |
| **[Glacier.Chrono](https://github.com/ian-cowley/Glacier.Chrono)** | 0 | Lock-free in-process time-series engine using Gorilla XOR compression and zone-map pruning. |
| **[Glacier.Forge](https://github.com/ian-cowley/Glacier.Forge)** | 4 | Native AOT JSONL validator and bulk loader for SQL Server and PostgreSQL with web cockpit. |
| **[Glacier.Grep](https://github.com/ian-cowley/Glacier.Grep)** | 1 | SIMD-accelerated UTF-8 file search CLI and Native AOT MCP server honoring `.gitignore` rules. |
| **[Glacier.DocTree](https://github.com/ian-cowley/Glacier.DocTree)** | 0 | Hierarchical Markdown AST parser and structural chunker preserving headings, lists, and code blocks. |
| **[Glacier.Scrape](https://github.com/ian-cowley/Glacier.Scrape)** | 1 / 4 | Zero-alloc `Span` HTML5 tokenizer, SoA DOM, CSS selector engine, polite crawler, CLI, and Scrape Inspector UI. |

---

## Pillar 2: Scientific Computing, Classical ML & Computer Vision (5)

![Pillar 2: Scientific Computing, ML & Vision](assets/pillar_02_science.jpg)

| Repository | Tier | Purpose |
| :--- | :---: | :--- |
| **[Glacier.Sci](https://github.com/ian-cowley/Glacier.Sci)** | 2 | Zero-alloc SIMD scientific computing: FFT, filters, distributions, hypothesis tests, optimization, ODEs, splines, sparse solvers. |
| **[Glacier.ML](https://github.com/ian-cowley/Glacier.ML)** | 2 | SIMD and CUDA classical ML (histogram GBDT, Random Forest, K-Means, PCA, L-BFGS) over `Glacier.Polaris` columns. |
| **[Glacier.Vision](https://github.com/ian-cowley/Glacier.Vision)** | 2 / 4 | Zero-alloc SIMD classical CV (filters, Canny, Otsu, morphology, contours, FAST/ORB, homography, optical flow, CLAHE) + Vision Studio UI. |
| **[Glacier.Onnx](https://github.com/ian-cowley/Glacier.Onnx)** | 0 | Pure C# parser, converter, and SIMD INT8/UINT8 execution engine for ONNX, TFLite, TensorFlow, and Keras models. |
| **[Glacier.Data](https://github.com/ian-cowley/Glacier.Data)** | 3 | Native AOT data pipeline, Keras-style training loop, distributed gradient bucketer, and telemetry bridge. |

---

## Pillar 3: Deep Learning, Bare-Metal GPU & Distributed Compute (9)

![Pillar 3: Tensors, Bare-Metal GPU & Distributed Compute](assets/pillar_03_gpu.jpg)

| Repository | Tier | Purpose |
| :--- | :---: | :--- |
| **[Glacier.Tensor](https://github.com/ian-cowley/Glacier.Tensor)** | 2 | N-dimensional strided tensor, reverse-mode autograd, mixed-precision AMP, and neural layers. |
| **[Glacier.Gpu](https://github.com/ian-cowley/Glacier.Gpu)** | 1 | Heterogeneous bare-metal GPU execution engine (direct CUDA, D3D12, Vulkan, HIP, Apple Metal). |
| **[Glacier.Compute](https://github.com/ian-cowley/Glacier.Compute)** | 1 | Pure C# SSA graph compiler, shader bytecode assembler (PTX, SPIR-V, DXIL), VRAM arena, and Ring AllReduce. |
| **[Glacier.Quant](https://github.com/ian-cowley/Glacier.Quant)** | 2 | SIMD and GPU quantization (`Q4_K_M`, `Q8_0`, `FP8`, 1-bit), `AWQ`/`GPTQ`/`imatrix` calibration, and GGUF/Safetensors writers. |
| **[Glacier.Tune](https://github.com/ian-cowley/Glacier.Tune)** | 2 | Pure C# LoRA/QLoRA fine-tuning, Direct Preference Optimization (DPO), and GGUF adapter merging. |
| **[Glacier.Cluster](https://github.com/ian-cowley/Glacier.Cluster)** | 3 | Distributed DAG scheduler, zero-copy Arrow IPC shuffle bus, and Ring AllReduce collective runtime. |
| **[Glacier.Strix](https://github.com/ian-cowley/Glacier.Strix)** | 3 | Bare-metal C++20 + Vulkan 1.4 RADV + Zen 5 AVX-512 MoE engine tuned for AMD Strix Point APUs. |
| **[Glacier.Inference](https://github.com/ian-cowley/Glacier.Inference)** | 3 | Pure C# LLM and MoE inference runtime with GGUF mmap, speculative decoding, and PagedAttention. |
| **[Glacier.Inference.Distributed](https://github.com/ian-cowley/Glacier.Inference.Distributed)** | 3 | Pipeline-parallel heterogeneous cluster inference and quantized activation transport across GPU nodes. |

---

## Pillar 4: LLM Serving, Agents, GraphRAG & Memory (10)

![Pillar 4: LLM Serving, Agents & GraphRAG](assets/pillar_04_agents.jpg)

| Repository | Tier | Purpose |
| :--- | :---: | :--- |
| **[Glacier.Serve](https://github.com/ian-cowley/Glacier.Serve)** | 3 | Native AOT SIMD HTTP server with continuous LLM batching, OpenAI, and KServe v2 endpoints. |
| **[Glacier.Cli](https://github.com/ian-cowley/Glacier.Cli)** | 4 | Unified `glacier` CLI for local GGUF inference, LoRA tuning, GraphRAG, PagedAttention serving, and audits. |
| **[Glacier.Agent](https://github.com/ian-cowley/Glacier.Agent)** | 4 | Autonomous agent runtime with OS sandbox, SIMD radix-trie tokenizer, HNSW index, and MCP transport. |
| **[Glacier.Rag](https://github.com/ian-cowley/Glacier.Rag)** | 2 | In-process GraphRAG unifying dense vector retrieval, CSR entity graph traversal, and LLM sessions. |
| **[Glacier.Vector](https://github.com/ian-cowley/Glacier.Vector)** | 1 | Embedded AVX-512/AVX2 SIMD vector similarity engine (HNSW, IVF-PQ, CsvSvdMips) and MCP server. |
| **[Glacier.Graph](https://github.com/ian-cowley/Glacier.Graph)** | 1 | Zero-allocation Forward Star CSR graph database and traversal engine with memory-mapped `.gcsr` files. |
| **[Glacier.MemEx](https://github.com/ian-cowley/Glacier.MemEx)** | 2 | Episodic agent memory combining temporal decay, binary/FP32 recall, PPR graph activation, and knapsack packing. |
| **[Glacier.Bundle](https://github.com/ian-cowley/Glacier.Bundle)** | 1 | Token-budgeted prompt compiler synthesizing `Polaris`, `Vector`, `Graph`, and `DocTree` slices. |
| **[Glacier.Clavier](https://github.com/ian-cowley/Glacier.Clavier)** | 2 | Non-autoregressive System-1 decision engine (`Choice`, `Noul`, `Score`) with conformal confidence gating. |
| **[Glacier.Inkling2](https://github.com/ian-cowley/Glacier.Inkling2)** | 3 | Looped-MoE inference optimization stack with selective loop-gate LoRA and 256K unified-memory context. |

---

## Pillar 5: Visualization, Media, Desktop, Mobile & IDEs (12)

![Pillar 5: Visualization, Media, Desktop & IDEs](assets/pillar_05_ui.jpg)

| Repository | Tier | Purpose |
| :--- | :---: | :--- |
| **[Glacier.Plot](https://github.com/ian-cowley/Glacier.Plot)** | 4 | GPU/SIMD 2D plotting engine rendering 10M+ points at 60–120 FPS with LTTB decimation over `Polaris`/`Tensor`. |
| **[Glacier.StatsViz](https://github.com/ian-cowley/Glacier.StatsViz)** | 4 | Declarative statistical visualization grammar, Gaussian KDE, violin, and ridge plots. |
| **[Glacier.Graphics](https://github.com/ian-cowley/Glacier.Graphics)** | 4 | Pure managed 2D vector path engine, analytical rasterizer, TrueType fonts, PNG/JPEG, and PDF 1.7 export. |
| **[Glacier.Media](https://github.com/ian-cowley/Glacier.Media)** | 3 | Generative audio, image, and video engine (FLUX.1 DiT, Wan 2.1, Kokoro/KittenTTS, Whisper STT). |
| **[Glacier.Desktop](https://github.com/ian-cowley/Glacier.Desktop)** | 4 | Retained-mode GPU UI engine, virtualized 1M-row grid, AVX-512 flexbox, and cross-platform HAL. |
| **[Glacier.Mobile](https://github.com/ian-cowley/Glacier.Mobile)** | 4 | Native AOT mobile UI tree, lock-free touch ring buffer, Metal/Vulkan swapchains, and edge inference host. |
| **[Glacier.Windowing](https://github.com/ian-cowley/Glacier.Windowing)** | 4 | Cross-platform native windowing, D3D12/Vulkan swapchain management, and sub-3 ms WASAPI audio HAL. |
| **[Glacier.Game](https://github.com/ian-cowley/Glacier.Game)** | 4 | AOT-compatible 2D/3D archetype ECS game and simulation engine with AVX-512 physics and tensor interop. |
| **[Glacier.Studio](https://github.com/ian-cowley/Glacier.Studio)** | 4 | Photino.Blazor desktop AI coding IDE, AST workspace graph, and distributed GPU cluster cockpit. |
| **[SpanCoder](https://github.com/ian-cowley/SpanCoder)** | 4 | Multi-process Avalonia 11 code editor and IDE isolating UI, text buffers, AI tools, and extensions (`Glacier.SpanCoder` locally). |
| **[Glacier.Notebook](https://github.com/ian-cowley/Glacier.Notebook)** | 4 | Persistent Roslyn C# + SQL + Markdown interactive notebook IDE with `.glnb`/`.ipynb` v4.5 support. |
| **[Glacier.Showcase](https://github.com/ian-cowley/Glacier.Showcase)** | 4 | Blazor Web Mission Control dashboard demonstrating 15+ Glacier libraries and live CPU/GPU telemetry. |

---

## Pillar 6: Security, Cryptography, Remote & Reporting (4)

![Pillar 6: Security, Cryptography, Remote & Reporting](assets/pillar_06_security.jpg)

| Repository | Tier | Purpose |
| :--- | :---: | :--- |
| **[Glacier.Codec](https://github.com/ian-cowley/Glacier.Codec)** | 1 | Hardware-accelerated crypto and compression (BLAKE3, AES-GCM, Argon2id, ML-KEM, Zstd, LZ4) over `Span<byte>`. |
| **[Glacier.Shield](https://github.com/ian-cowley/Glacier.Shield)** | 4 | Read-only Native AOT post-quantum cryptography (`glacier-pqc`) TLS/SSH scanner and migration advisor. |
| **[Glacier.Remote](https://github.com/ian-cowley/Glacier.Remote)** | 4 | Zero-allocation P2P LAN remote desktop engine (DXGI/NVENC on Windows, PipeWire/uinput on Linux, Avalonia UI). |
| **[tinypdf-csharp](https://github.com/ian-cowley/tinypdf-csharp)** | 4 | Zero-dependency vector PDF generator producing 20,000+ PDFs/sec with pooled buffer recycling. |

---

## Workspace Companion, Trading, Media & Verification Modules (7)

In addition to the 49 public catalog repositories above, the local Glacier workspace maintains seven companion modules:

| Module | Tier / Pillar | Purpose |
| :--- | :---: | :--- |
| **[Glacier.Ecosystem](https://github.com/ian-cowley/Glacier.Ecosystem)** | Hub | Central architecture specs, onboarding guides, use cases, and 4-track training curriculum with `.glnb`/`.ipynb` labs. |
| `Glacier.LittleBit` | Tier 2 / Pillar 3 | Sub-1-bit (`<1` BPW) dual-sign `.gltb` encoder, QAT trainer, AVX-512 VBMI T-MAC LUT kernels, and zero-PCIe D3D12 runner (`glacier-lbit`). |
| `Glacier.Video` | Tier 4 / Pillar 5 | Remotion + FFmpeg programmatic broadcast studio generating technical explainers and YouTube series for Glacier Software. |
| **[Glacier.Predict](https://github.com/ian-cowley/Glacier.Predict)** | Tier 4 / Pillar 6 | Native AOT Polymarket CLOB quant engine using SIMD order-book scanning and `0%`-fee `PostOnly` Maker execution. |
| `Glacier.Predict.Equity` | Tier 4 / Pillar 6 | Protected-portfolio Trading 212 equity and ETF swing momentum engine gated by `Glacier.Oracle`. |
| `Glacier.Oracle` | Tier 3 / Pillar 6 | Native AOT Gemini Google Search-grounded decision arbiter HTTP API serving `Predict` and `Predict.Equity`. |
| `Glacier.E2E.Tests` | Verification | Cross-tier integration and end-to-end test suite exercising CLI binaries, serving, GraphRAG, UIs, and security invariants. |
