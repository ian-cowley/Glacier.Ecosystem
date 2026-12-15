# Use Case 06: Secure Edge, Bulk ETL & Remote Operations

![Secure Edge & Remote Operations](assets/uc06_edge_remote.jpg)

**Packages:** [`Glacier.Shield`](https://github.com/ian-cowley/Glacier.Shield), [`Glacier.Codec`](https://github.com/ian-cowley/Glacier.Codec), [`Glacier.Forge`](https://github.com/ian-cowley/Glacier.Forge), [`Glacier.Remote`](https://github.com/ian-cowley/Glacier.Remote), [`Glacier.Mobile`](https://github.com/ian-cowley/Glacier.Mobile) (`2.0.0`), [`Glacier.Game`](https://github.com/ian-cowley/Glacier.Game) (`2.0.0`), [`Glacier.Onnx`](https://github.com/ian-cowley/Glacier.Onnx) (`2.0.0`), [`SpanCoder`](https://github.com/ian-cowley/SpanCoder)

## Problem Solved

Enterprise engineering teams need post-quantum cryptography readiness checks, zero-alloc database ingestion, on-device mobile/edge execution, and secure LAN remote administration without cloud dependencies.

## System Map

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
    Shield["Passive PQC Audit\nGlacier.Shield"] -->|"Migration Findings"| Codec["BLAKE3 / ML-KEM / Zstd\nGlacier.Codec"]
    JSONL["JSONL Streams"] -->|"UTF-8 Span Validation"| Forge["Bulk SQL / PG Loader\nGlacier.Forge"]
    Host["LAN Desktop Host\nGlacier.Remote"] <-->|"Encrypted Frame Stream"| Client["Avalonia Viewer\nGlacier.Remote.App"]
    Edge["On-Device UI & ONNX\nGlacier.Mobile 2.0 & Onnx 2.0"] <--> Codec
    Sim["Parallel ECS & Physics\nGlacier.Game 2.0"] <--> Edge

    style Shield fill:#181a20,stroke:#f43f5e,color:#e5e7eb
    style Codec fill:#181a20,stroke:#f43f5e,color:#e5e7eb
    style Forge fill:#181a20,stroke:#10b981,color:#e5e7eb
    style Host fill:#181a20,stroke:#f43f5e,color:#e5e7eb
    style Client fill:#181a20,stroke:#f59e0b,color:#e5e7eb
    style Edge fill:#181a20,stroke:#f59e0b,color:#e5e7eb
```

## Integration Steps

1. Scan codebases, certificates, and live TLS/SSH endpoints read-only with `Glacier.Shield` (`glacier-pqc`).
2. Upgrade hashing, compression, and key exchange primitives using `Glacier.Codec` (BLAKE3, AES-GCM, ML-KEM, Zstandard).
3. Validate and bulk-load JSONL streams directly into SQL Server or PostgreSQL with `Glacier.Forge`.
4. Administer local build nodes or mobile edge targets over LAN with `Glacier.Remote`, host `GlacierOnnxEdgeRunner` (`Glacier.Onnx 2.0.0` `ExecutionWorkspace` + `IThermalMonitor`) inside `Glacier.Mobile 2.0.0` (`VulkanMobileSwapchain` + `VirtualList` + `SemanticsTree`), and run Native AOT 2D/3D simulations via `Glacier.Game 2.0.0` (`SystemScheduler` + `DynamicBvh2D`/`3D` + D3D12/Vulkan `GpuSpriteRenderer`).

Review cross-cutting security standards in [Standards & Testing Playbook](../STANDARDS_AND_TESTING.md).
