# Use Case 02: End-to-End Data Science & Research Pipeline

![End-to-End Data Science Pipeline](assets/uc02_data_science.jpg)

**Packages:** [`Glacier.Scrape`](https://github.com/ian-cowley/Glacier.Scrape) (`2.0.0`), [`Glacier.Formats`](https://github.com/ian-cowley/Glacier.Formats) (`2.0.0`), [`Glacier.Polaris`](https://github.com/ian-cowley/Glacier.Polaris), [`Glacier.Sql`](https://github.com/ian-cowley/Glacier.Sql) (`2.0.0`), [`Glacier.Sci`](https://github.com/ian-cowley/Glacier.Sci), [`Glacier.Plot`](https://github.com/ian-cowley/Glacier.Plot) (`2.0.0`), [`Glacier.Notebook`](https://github.com/ian-cowley/Glacier.Notebook) (`2.0.0`)

## Problem Solved

Analysts routinely combine Scrapy or BeautifulSoup, PyArrow, Pandas, DuckDB, SciPy, Matplotlib, and Jupyter across separate Python virtual environments. This blueprint runs the full loop inside pure C# `.NET 10` and `Glacier.Notebook 2.0.0`.

## Data Pipeline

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
    Web["HTML, Sitemaps & Markdown\nGlacier.Scrape 2.0"] -->|"0 B Tokenizer"| DF["Columnar DataFrame & Parquet v2\nGlacier.Polaris & Formats 2.0"]
    DF -->|"CTEs & Window Funcs"| Sql["Query Engine\nGlacier.Sql 2.0"]
    Sql -->|"Contiguous Spans"| Sci["FFT, Filters & Stats\nGlacier.Sci"]
    Sci -->|"LTTB / OHLC / 3D"| Plot["GPU & SVG Charts\nGlacier.Plot 2.0"]
    Plot -->|"Reactive DAG & Widgets"| NB["Interactive Cells\nGlacier.Notebook 2.0"]

    style Web fill:#181a20,stroke:#10b981,color:#e5e7eb
    style DF fill:#181a20,stroke:#10b981,color:#e5e7eb
    style Sql fill:#181a20,stroke:#06b6d4,color:#e5e7eb
    style Sci fill:#181a20,stroke:#06b6d4,color:#e5e7eb
    style Plot fill:#181a20,stroke:#f59e0b,color:#e5e7eb
    style NB fill:#181a20,stroke:#f59e0b,color:#e5e7eb
```

## Integration Steps

1. Extract structured tables and clean Markdown from HTML or SPAs with `Glacier.Scrape 2.0.0` (`CompactHtmlDocument`, `StructuredExtractor`, `ContentExtractor`, `HtmlToMarkdownConverter`, `SitemapParser`).
2. Load rows into `Glacier.Polaris` (or read/write Parquet v2 and standard `ARROW1` IPC via `Glacier.Formats 2.0.0`) and run `WITH` CTEs, window functions, and range joins with `Glacier.Sql 2.0.0`.
3. Pass contiguous `double` spans straight to `Glacier.Sci` for Butterworth filtering, FFT, Welch PSD, and hypothesis testing.
4. Render inline SVG, PNG, JPEG, or WebP charts (`SignalPlot`, `OhlcPlot`, `ContourPlot`, `Surface3DPlot`) in `Glacier.Notebook 2.0.0` with Reactive DAG cascades, Roslyn IntelliSense, and two-way `Slider`/`Dropdown` widgets.

## Minimal C# Blueprint

```csharp
using Glacier.Scrape.Dom;
using Glacier.Scrape.Extract;
using Glacier.Sci.Stats;

var doc = CompactHtmlDocument.Parse(html);
var table = StructuredExtractor.ExtractFirstTable(doc);
double[] values = table.Rows.Select(r => double.Parse(r[1])).ToArray();
var summary = DescriptiveStats.Describe(values);
```

Try the interactive labs in [Track 1: Python to Glacier](../training/track_01_python_to_glacier.md).
