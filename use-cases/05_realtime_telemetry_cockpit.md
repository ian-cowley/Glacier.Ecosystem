# Use Case 05: Real-Time Telemetry Cockpit & Automated Reporting

![Real-Time Telemetry Cockpit](assets/uc05_telemetry.jpg)

**Packages:** [`Glacier.Chrono`](https://github.com/ian-cowley/Glacier.Chrono), [`Glacier.Storage`](https://github.com/ian-cowley/Glacier.Storage), [`Glacier.Formats`](https://github.com/ian-cowley/Glacier.Formats), [`Glacier.Polaris`](https://github.com/ian-cowley/Glacier.Polaris), [`Glacier.Plot`](https://github.com/ian-cowley/Glacier.Plot), [`Glacier.Graphics`](https://github.com/ian-cowley/Glacier.Graphics), [`Glacier.Desktop`](https://github.com/ian-cowley/Glacier.Desktop), [`Glacier.Showcase`](https://github.com/ian-cowley/Glacier.Showcase)

## Problem Solved

Monitoring systems often split ingestion, archival, live charting, and PDF report export across separate databases, Python scripts, and headless Chromium containers. Glacier handles high-frequency ingestion through PDF generation in one stack.

## Flow Diagram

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
    Stream["Sensor / Tick Stream"] -->|"Lock-Free Buffer"| Chrono["Time-Series Kernel\nGlacier.Chrono"]
    Chrono -->|"Export Arrow / Parquet"| Store["ACID WAL & Formats\nGlacier.Storage & Formats"]
    Chrono -->|"Zero-Copy Span"| Plot["60 FPS LTTB Charts\nGlacier.Plot"]
    Plot --> UI["Desktop / Blazor Cockpit\nGlacier.Desktop & Showcase"]
    Chrono -->|"Batch Summary"| PDF["PDF 1.7 Export\nGlacier.Graphics"]

    style Stream fill:#131419,stroke:#8b93a3,color:#e5e7eb
    style Chrono fill:#181a20,stroke:#10b981,color:#e5e7eb
    style Store fill:#181a20,stroke:#10b981,color:#e5e7eb
    style Plot fill:#181a20,stroke:#f59e0b,color:#e5e7eb
    style UI fill:#181a20,stroke:#f59e0b,color:#e5e7eb
    style PDF fill:#181a20,stroke:#f43f5e,color:#e5e7eb
```

## Integration Steps

1. Ingest timestamped events into `Glacier.Chrono` using lock-free ring buffers and Gorilla XOR compression.
2. Persist durable snapshots with `Glacier.Storage` and export historical partitions to Parquet via `Glacier.Formats`.
3. Render millions of historical points at 60 FPS using `Glacier.Plot` SIMD LTTB decimation inside `Glacier.Desktop` or `Glacier.Showcase`.
4. Generate client summary PDFs directly in-process via `Glacier.Graphics` (`Pdf17Writer`).

Explore UI testing and layout patterns in [Track 4: Glacier UIs & Quality Gates](../training/track_04_glacier_uis_testing.md).
