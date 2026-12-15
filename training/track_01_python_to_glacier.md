# Track 1: Python Data Scientist to Glacier C#

![Track 1: Python to Glacier](assets/track01_python.jpg)

**Estimated Time:** 4–6 hours · **Target Runtime:** `.NET 10` (`net10.0`) · **Audience:** Python data scientists, quantitative analysts, and .NET engineers replacing Python/C++ pipelines.

Python data pipelines stitch together Pandas, DuckDB, SciPy, BeautifulSoup, OpenCV, Scikit-Learn, and Matplotlib across C, Cython, and subprocess boundaries. This four-module course teaches you how to run that entire analytical workflow in one pure C# `.NET 10` process using shared memory buffers, SIMD vector intrinsics, and Native AOT compilation.

## Prerequisites

- [.NET 10 SDK](https://dotnet.microsoft.com/download) installed ([getting started guide](../GETTING_STARTED.md))
- Familiarity with Python data tools (Pandas, SciPy, Scikit-Learn, or Jupyter) and basic C# syntax
- Optional: a local clone of [`Glacier.Notebook`](https://github.com/ian-cowley/Glacier.Notebook) to run the companion `.glnb` and `.ipynb` labs interactively

## Curriculum Map

| Module | Topic & Core Packages | Runnable Lab & Sample | Estimated Time |
| :--- | :--- | :--- | :---: |
| **[Module 1: DataFrames & Embedded SQL](track-01/module-01.md)** | `Glacier.Polaris`, `Glacier.Sql` (`2.0.0`), `Glacier.Formats` (`2.0.0`) | [`01_polaris_and_sql_lab.glnb`](labs/01_polaris_and_sql_lab.glnb), `Glacier.Sql.Demo`, `Glacier.Formats.Demo` | 60–90 min |
| **[Module 2: Signal Processing, FFT & Statistics](track-01/module-02.md)** | `Glacier.Sci` (`Signal`, `Stats`) | [`02_sci_fft_and_stats_lab.glnb`](labs/02_sci_fft_and_stats_lab.glnb), `Glacier.Sci.Demo` | 60–90 min |
| **[Module 3: Zero-Alloc HTML Scraping & Classical/GPU Vision](track-01/module-03.md)** | `Glacier.Scrape` (`2.0.0`), `Glacier.Vision` (`2.0.0`) | [`03_vision_and_scrape_lab.glnb`](labs/03_vision_and_scrape_lab.glnb) | 60–90 min |
| **[Module 4: Time-Series, Tabular ML & Interactive Notebooks](track-01/module-04.md)** | `Glacier.Chrono`, `Glacier.ML` (`2.0.0`), `Glacier.Plot` (`2.0.0`), `Glacier.Notebook` (`2.0.0`) | [`04_full_stack_python_migration.ipynb`](labs/04_full_stack_python_migration.ipynb), [`09_ml_and_chrono_lab.glnb`](labs/09_ml_and_chrono_lab.glnb), `Glacier.Chrono.Demo`, `Glacier.ML.Demo` | 90 min |

## Python Stack Translation at a Glance

| Python Library | Glacier C# Equivalent | Shared Memory / Performance Edge |
| :--- | :--- | :--- |
| **Pandas / Polars** | [`Glacier.Polaris`](https://github.com/ian-cowley/Glacier.Polaris) | 64B-aligned unmanaged columns (`NativeMemoryOwner<T>`), `QueryOptimizer` pushdown |
| **DuckDB / SQLite** | [`Glacier.Sql`](https://github.com/ian-cowley/Glacier.Sql) (`v2.0.0`) | T-SQL CTEs, window functions, set ops, range joins, and direct file queries over `LazyFrame` + `glacier.wal` |
| **PyArrow / Parquet** | [`Glacier.Formats`](https://github.com/ian-cowley/Glacier.Formats) (`v2.0.0`) | Zero-reflection Parquet v1 & v2 (`Zstd`, `DATA_PAGE_V2`, Bloom filters), standard `ARROW1` IPC, 64-bit `FastLanesBitUnpacker` |
| **SciPy / NumPy Stats** | [`Glacier.Sci`](https://github.com/ian-cowley/Glacier.Sci) | `0 B` steady-state FFT, `FiltFilt`, `DescriptiveStats`, and `WelchTTest` over `Span<double>` |
| **BeautifulSoup / Scrapy** | [`Glacier.Scrape`](https://github.com/ian-cowley/Glacier.Scrape) (`v2.0.0`) | `SearchValues<T>` HTML5 tokenizer (`0 B` steady-state), readability `ContentExtractor`, RAG Markdown, `SitemapParser`, `CdpPageRenderer` |
| **OpenCV (`cv2`)** | [`Glacier.Vision`](https://github.com/ian-cowley/Glacier.Vision) (`v2.0.0`) | `ImageBuffer<T>` (`0 B` SIMD), `Glacier.Vision.Gpu` (CUDA/HIP/Vulkan/D3D12), `Glacier.Vision.Neural` (`Onnx 2.0`), 3D PnP/SGBM |
| **Scikit-Learn / XGBoost / SHAP** | [`Glacier.ML`](https://github.com/ian-cowley/Glacier.ML) (`v2.0.0`) | Zero-copy `FeatureMatrix` over `Polaris`, GOSS/EFB GBDT, `0.0 B/op` `LinearTreeSHAP`, CUDA/ROCm HIP kernels |
| **Matplotlib / Jupyter** | [`Glacier.Plot`](https://github.com/ian-cowley/Glacier.Plot) (`v2.0.0`) + [`Glacier.Notebook`](https://github.com/ian-cowley/Glacier.Notebook) (`v2.0.0`) | `10M -> 1,920 px` LTTB (`2.461 ms`), `OhlcPlot`/`Surface3DPlot`, Reactive DAG, Roslyn IntelliSense, two-way widgets |

## Pipeline Architecture Across Track 1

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
    Ingest["Glacier.Scrape 2.0 / Glacier.Chrono\n(HTML5 DOM, Markdown & Telemetry)"] --> Tabular["Glacier.Polaris / Glacier.Sql 2.0\n(Columns, CTEs & Window Funcs)"]
    Tabular --> Formats["Glacier.Formats 2.0\n(Parquet v2 & ARROW1 IPC)"]
    Tabular --> Compute["Glacier.Sci / Glacier.ML 2.0\n(0 B FFT, Stats & GBDT / TreeSHAP)"]
    Vision["Glacier.Vision 2.0\n(SIMD & GPU Filters, 3D, Neural)"] --> Compute
    Compute --> Output["Glacier.Plot 2.0 / Glacier.Notebook 2.0\n(OHLC/3D Charts, Reactive DAG, Widgets)"]
```

## How to Work Through Each Module

1. Read **Why This Matters** and the **Mental Model** diagram first so memory ownership rules (`IDisposable`, `Span<T>`, `ArrayPool<T>`) click before writing code.
2. Run the verified console demos from the workspace root as you progress through Modules 1–4:

```powershell
dotnet run --project Glacier.Sql/samples/Glacier.Sql.Demo/Glacier.Sql.Demo.csproj -c Release
dotnet run --project Glacier.Formats/samples/Glacier.Formats.Demo/Glacier.Formats.Demo.csproj -c Release
dotnet run --project Glacier.Sci/samples/Glacier.Sci.Demo/Glacier.Sci.Demo.csproj -c Release
dotnet run --project Glacier.Chrono/samples/Glacier.Chrono.Demo/Glacier.Chrono.Demo.csproj -c Release
dotnet run --project Glacier.ML/samples/Glacier.ML.Demo/Glacier.ML.Demo.csproj -c Release
```

3. Open [`Glacier.Notebook`](https://github.com/ian-cowley/Glacier.Notebook) to run the matching `.glnb` and `.ipynb` labs interactively:

```powershell
dotnet run --project Glacier.Notebook/src/Glacier.Notebook.App/Glacier.Notebook.App.csproj -c Release
```

4. Complete each module's **Hands-On Exercise** before opening the `<details>` solution, then test your understanding against the **Self-Check** questions.

## After Track 1

Once all four module exercises compile and pass:

- **Module 1 Checkpoint:** Filter a `Glacier.Polaris` CSV pipeline, aggregate with `Glacier.Sql`, and round-trip Parquet/IPC bytes with `Crc32c` verification.
- **Module 2 Checkpoint:** Run `FiltFilt` + `Fft.Forward` + `WelchTTest` with `0 B` steady-state heap allocation confirmed by `GC.GetAllocatedBytesForCurrentThread()`.
- **Module 3 Checkpoint:** Parse static HTML tables via `CompactHtmlDocument` and run SIMD `Rgb24ToGray8` + `Canny` edge detection over pooled `ImageBuffer<T>` views.
- **Module 4 Checkpoint:** Stream telemetry structs into `HotRingBuffer<T>`, cluster `Float32Series` columns with `FitKMeans`, and export SVG plots inside `.glnb` / `.ipynb` notebooks.

Next steps:

- Design multi-package systems in [Use Case 02: Data Science Pipeline](../use-cases/02_data_science_pipeline.md).
- Continue to [Track 2: Enterprise AI & GraphRAG](track_02_enterprise_ai_rag.md) or [Track 3: Zero-Alloc & GPU Systems](track_03_zero_alloc_gpu.md).
- Keep the [Python-to-Glacier Rosetta Stone](../PYTHON_TO_GLACIER.md) handy for quick API lookups.
