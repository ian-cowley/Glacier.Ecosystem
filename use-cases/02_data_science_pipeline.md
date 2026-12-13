# Use Case 02: End-to-End Data Science & Research Pipeline

![End-to-End Data Science Pipeline](assets/uc02_data_science.jpg)

**Packages:** [`Glacier.Scrape`](https://github.com/ian-cowley/Glacier.Scrape), [`Glacier.Polaris`](https://github.com/ian-cowley/Glacier.Polaris), [`Glacier.Sql`](https://github.com/ian-cowley/Glacier.Sql), [`Glacier.Sci`](https://github.com/ian-cowley/Glacier.Sci), [`Glacier.Plot`](https://github.com/ian-cowley/Glacier.Plot), [`Glacier.StatsViz`](https://github.com/ian-cowley/Glacier.StatsViz), [`Glacier.Notebook`](https://github.com/ian-cowley/Glacier.Notebook)

## Problem Solved

Analysts routinely combine Scrapy or BeautifulSoup, Pandas, DuckDB, SciPy, Matplotlib, and Jupyter across separate Python virtual environments. This blueprint runs the full loop inside pure C# `.NET 10` and `Glacier.Notebook`.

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
    Web["HTML & Tables\nGlacier.Scrape"] -->|"0 B Tokenizer"| DF["Columnar DataFrame\nGlacier.Polaris"]
    DF -->|"T-SQL Joins"| Sql["Query Engine\nGlacier.Sql"]
    Sql -->|"Contiguous Spans"| Sci["FFT, Filters & Stats\nGlacier.Sci"]
    Sci -->|"LTTB / KDE"| Plot["SVG & 60 FPS Plots\nGlacier.Plot & StatsViz"]
    Plot -->|"Inline Display()"| NB["Interactive Cells\nGlacier.Notebook"]

    style Web fill:#181a20,stroke:#10b981,color:#e5e7eb
    style DF fill:#181a20,stroke:#10b981,color:#e5e7eb
    style Sql fill:#181a20,stroke:#06b6d4,color:#e5e7eb
    style Sci fill:#181a20,stroke:#06b6d4,color:#e5e7eb
    style Plot fill:#181a20,stroke:#f59e0b,color:#e5e7eb
    style NB fill:#181a20,stroke:#f59e0b,color:#e5e7eb
```

## Integration Steps

1. Extract structured tables from HTML with `Glacier.Scrape` (`CompactHtmlDocument` + `StructuredExtractor`).
2. Load rows into `Glacier.Polaris` and run aggregations or joins with `Glacier.Sql`.
3. Pass contiguous `double` spans straight to `Glacier.Sci` for Butterworth filtering, FFT, Welch PSD, and hypothesis testing.
4. Render inline SVG charts in `Glacier.Notebook` via `Glacier.Plot` and `Display(...)`.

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
