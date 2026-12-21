# End-to-End Multi-Package Use Cases

Each blueprint combines **4 to 8 Glacier repositories** inside one zero-copy `.NET 10+` process. Follow [Your First 15 Minutes with Glacier](../GETTING_STARTED.md) before walking through these system designs.

| Blueprint | Primary Packages | Target Workload |
| :--- | :--- | :--- |
| **[01. Enterprise GraphRAG & Agent Memory](01_enterprise_graphrag.md)** | `DocTree`, `Vector` (`2.0`), `Graph`, `MemEx`, `Bundle`, `Rag`, `Inference`, `Serve`, `Agent` | Grounded document QA, Vamana/Int4/filtered vector recall, and long-horizon agents |
| **[02. End-to-End Data Science & Research](02_data_science_pipeline.md)** | `Scrape` (`2.0`), `Formats` (`2.0`), `Polaris`, `Sql` (`2.0`), `Sci`, `Plot` (`2.0`), `Notebook` (`2.0`) | Web/Markdown extraction, Parquet v2, CTEs/window SQL, FFT/stats, OHLC/3D plots, Reactive DAG notebooks |
| **[03. Classical CV, Neural Vision & ML Inspection](03_computer_vision_ml.md)** | `Vision` (`2.0`), `Graphics` (`2.0`), `ML` (`2.0`), `Onnx` (`2.0`), `Tensor` (`2.0`), `Data` (`2.0`) | Zero-alloc & GPU CV, YOLO/SAM2/OCR, TreeSHAP GBDT, FlashAttention autograd, and AMP training |
| **[04. Distributed Consumer-GPU LLM Cluster](04_distributed_llm_cluster.md)** | `Gpu` (`2.0`), `Inference`, `Cluster`, `Tensor` (`2.0`), `Data` (`2.0`), `Quant`, `Tune`, `Engine`, `Studio` | Unified CUDA/HIP/Vulkan/D3D12 fabric, pipeline-parallel serving, FSDP, and LoRA tuning |
| **[05. Real-Time Telemetry & Executive Reporting](05_realtime_telemetry_cockpit.md)** | `Chrono`, `Storage`, `Formats` (`2.0`), `Polaris`, `Plot` (`2.0`), `Graphics` (`2.0`), `Desktop` (`2.0`), `Showcase` | Tick ingestion, Parquet v2/Arrow IPC, 60 FPS GPU plots, `IGpuSwapchain` UIs, and vector SVG/PDFs |
| **[06. Secure Edge, Gaming & Remote Operations](06_secure_edge_and_remote.md)** | `Shield`, `Codec`, `Forge`, `Remote`, `Mobile` (`2.0`), `Game` (`2.0`), `Onnx` (`2.0`), `SpanCoder` | Post-quantum audits, bulk ETL, P2P remote desktop, mobile edge ONNX, and parallel 2D/3D ECS |
