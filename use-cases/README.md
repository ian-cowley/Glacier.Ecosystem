# End-to-End Multi-Package Use Cases

Each blueprint combines **4 to 8 Glacier repositories** inside one zero-copy `.NET 10+` process. Follow [Your First 15 Minutes with Glacier](../GETTING_STARTED.md) before walking through these system designs.

| Blueprint | Primary Packages | Target Workload |
| :--- | :--- | :--- |
| **[01. Enterprise GraphRAG & Agent Memory](01_enterprise_graphrag.md)** | `DocTree`, `Vector`, `Graph`, `MemEx`, `Bundle`, `Rag`, `Inference`, `Serve`, `Agent` | Grounded document QA and long-horizon autonomous agents |
| **[02. End-to-End Data Science & Research](02_data_science_pipeline.md)** | `Scrape`, `Polaris`, `Sql`, `Sci`, `Plot`, `StatsViz`, `Notebook` | Web extraction, SQL joins, FFT/stats, and interactive charts |
| **[03. Classical CV & ML Inspection](03_computer_vision_ml.md)** | `Vision`, `Graphics`, `ML`, `Onnx`, `Tensor` | Zero-alloc defect detection, feature matching, and classification |
| **[04. Distributed Consumer-GPU LLM Cluster](04_distributed_llm_cluster.md)** | `Inference`, `Inference.Distributed`, `Cluster`, `Quant`, `Tune`, `Strix`, `Studio` | Pipeline-parallel 14B–35B LLM serving and in-VRAM LoRA tuning |
| **[05. Real-Time Telemetry & Executive Reporting](05_realtime_telemetry_cockpit.md)** | `Chrono`, `Storage`, `Formats`, `Polaris`, `Plot`, `Desktop`, `Showcase`, `tinypdf-csharp` | High-frequency tick ingestion, 60 FPS live plots, and instant PDFs |
| **[06. Secure Edge, ETL & Remote Operations](06_secure_edge_and_remote.md)** | `Shield`, `Codec`, `Forge`, `Remote`, `Mobile`, `SpanCoder` | Post-quantum audits, bulk SQL/PG ETL, P2P remote desktop, and mobile edge |
