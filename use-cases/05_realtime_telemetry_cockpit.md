# Use Case 05: Real-Time Telemetry Cockpit & Automated Reporting

**Packages:** `Glacier.Chrono`, `Glacier.Storage`, `Glacier.Formats`, `Glacier.Polaris`, `Glacier.Plot`, `Glacier.Desktop`, `Glacier.Showcase`, `tinypdf-csharp`

## Problem Solved

Monitoring systems often split ingestion, archival, live charting, and PDF report export across separate databases, Python scripts, and headless Chromium containers. Glacier handles high-frequency ingestion through PDF generation in one stack.

## Flow Diagram

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'darkMode': true }}}%%
flowchart LR
    Stream["Sensor / Tick Stream"] -->|"Lock-Free Buffer"| Chrono["Time-Series Kernel\nGlacier.Chrono"]
    Chrono -->|"Export Arrow / Parquet"| Store["ACID WAL & Formats\nGlacier.Storage & Formats"]
    Chrono -->|"Zero-Copy Span"| Plot["60 FPS LTTB Charts\nGlacier.Plot"]
    Plot --> UI["Desktop / Blazor Cockpit\nGlacier.Desktop & Showcase"]
    Chrono -->|"Batch Summary"| PDF["Vector PDF Export\ntinypdf-csharp"]

    style Stream fill:#30363d,stroke:#8b949e,color:#ffffff
    style Chrono fill:#1f6feb,stroke:#58a6ff,color:#ffffff
    style Store fill:#238636,stroke:#3fb950,color:#ffffff
    style Plot fill:#8957e5,stroke:#bc8cff,color:#ffffff
    style UI fill:#1f6feb,stroke:#58a6ff,color:#ffffff
    style PDF fill:#238636,stroke:#3fb950,color:#ffffff
```

## Integration Steps

1. Ingest timestamped events into `Glacier.Chrono` using lock-free ring buffers and Gorilla XOR compression.
2. Persist durable snapshots with `Glacier.Storage` and export historical partitions to Parquet via `Glacier.Formats`.
3. Render millions of historical points at 60 FPS using `Glacier.Plot` SIMD LTTB decimation inside `Glacier.Desktop` or `Glacier.Showcase`.
4. Generate batch client summary PDFs at high throughput with `tinypdf-csharp`.
