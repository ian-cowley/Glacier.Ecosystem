# Glacier Ecosystem Training Curriculum

![Glacier 4-Track Training Roadmap](../assets/training_roadmap.jpg)

Choose a role-based track below. Each track pairs four hands-on modules with runnable `.glnb` and `.ipynb` labs built for **`Glacier.Notebook`**.

---

## Learning Tracks

| Track | Audience | Core Packages | Target Outcome |
| :--- | :--- | :--- | :--- |
| **[Track 1: Python to Glacier](track_01_python_to_glacier.md)** | Python Data Scientists & Analysts | `Polaris`, `Sql`, `Sci`, `Vision`, `Scrape`, `Plot`, `Notebook` | Replace Pandas, SciPy, OpenCV, BeautifulSoup, and Jupyter in one weekend |
| **[Track 2: Enterprise AI & GraphRAG](track_02_enterprise_ai_rag.md)** | .NET Backend & AI Engineers | `DocTree`, `Vector`, `Graph`, `MemEx`, `Bundle`, `Rag`, `Agent`, `Serve` | Build local grounded GraphRAG and autonomous MCP tool agents in-process |
| **[Track 3: Zero-Alloc & GPU Systems](track_03_zero_alloc_gpu.md)** | Systems & Performance Engineers | `Tensor`, `Gpu`, `Compute`, `Quant`, `Tune`, `Inference`, `Cluster` | Write `0 B` SIMD kernels, PagedAttention serving, and multi-GPU pipelines |
| **[Track 4: Glacier UIs & Quality Gates](track_04_glacier_uis_testing.md)** | Desktop, Web & QA Engineers | `Studio`, `SpanCoder`, `Desktop`, `Mobile`, `Remote`, `Showcase`, `Forge` | Ship Matte Obsidian UIs with Help drawers, `bunit`/`Avalonia.Headless`, and Playwright E2E |

---

## Runnable Lab Notebooks

Open any lab file directly inside **`Glacier.Notebook`** via **Import `.ipynb` / `.glnb`**:

| Lab File | Format | Covers |
| :--- | :---: | :--- |
| **[01. Polaris DataFrames & T-SQL](labs/01_polaris_and_sql_lab.glnb)** | `.glnb` | DataFrame construction, vectorized filters, and `Glacier.Sql` aggregations |
| **[02. SciPy-Class FFT & Statistics](labs/02_sci_fft_and_stats_lab.glnb)** | `.glnb` | Butterworth filtering, Radix-2 FFT, peak finding, and Welch's t-test |
| **[03. Scraping & Classical Computer Vision](labs/03_vision_and_scrape_lab.glnb)** | `.glnb` | CSS selector extraction paired with Sobel/Otsu edge & contour inspection |
| **[04. Full-Stack Python Migration](labs/04_full_stack_python_migration.ipynb)** | `.ipynb` v4.5 | End-to-end Jupyter-compatible C# lab combining `Scrape`, `Polaris`, `Sci`, and `Plot` |

```powershell
# Launch Glacier.Notebook to run any lab interactively
dotnet run --project Glacier.Notebook/src/Glacier.Notebook.App/Glacier.Notebook.App.csproj -c Release
```
