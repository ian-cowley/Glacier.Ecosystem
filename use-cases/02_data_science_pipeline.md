# Use Case 02: End-to-End Data Science & Research Pipeline

**Packages:** `Glacier.Scrape`, `Glacier.Polaris`, `Glacier.Sql`, `Glacier.Sci`, `Glacier.Plot`, `Glacier.StatsViz`, `Glacier.Notebook`

## Problem Solved

Analysts routinely combine Scrapy/BeautifulSoup, Pandas, DuckDB, SciPy, Matplotlib, and Jupyter across brittle Python environments. This blueprint runs the complete loop inside pure C# `.NET 10` and `Glacier.Notebook`.

## Data Pipeline

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'darkMode': true }}}%%
flowchart LR
    Web["HTML & Tables\nGlacier.Scrape"] -->|"0 B Tokenizer"| DF["Columnar DataFrame\nGlacier.Polaris"]
    DF -->|"T-SQL Joins"| Sql["Query Engine\nGlacier.Sql"]
    Sql -->|"Contiguous Spans"| Sci["FFT, Filters & Stats\nGlacier.Sci"]
    Sci -->|"LTTB / KDE"| Plot["SVG & 60 FPS Plots\nGlacier.Plot & StatsViz"]
    Plot -->|"Inline Display()"| NB["Interactive Cells\nGlacier.Notebook"]

    style Web fill:#238636,stroke:#3fb950,color:#ffffff
    style DF fill:#1f6feb,stroke:#58a6ff,color:#ffffff
    style Sql fill:#1f6feb,stroke:#58a6ff,color:#ffffff
    style Sci fill:#1f6feb,stroke:#58a6ff,color:#ffffff
    style Plot fill:#8957e5,stroke:#bc8cff,color:#ffffff
    style NB fill:#238636,stroke:#3fb950,color:#ffffff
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
