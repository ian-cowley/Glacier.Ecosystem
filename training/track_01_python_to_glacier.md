# Track 1: Python Data Scientist to Glacier C#

**Estimated Time:** 4–6 hours · **Prerequisites:** Basic C# syntax and familiarity with Pandas, SciPy, or Jupyter

---

## Module 1: DataFrames & Embedded SQL (`Glacier.Polaris` + `Glacier.Sql`)

1. Launch `Glacier.Notebook` and import [`labs/01_polaris_and_sql_lab.glnb`](labs/01_polaris_and_sql_lab.glnb).
2. Create typed columns (`string`, `double`, `long`) and filter rows without boxing.
3. Query the active session `DataFrame` inside a `Sql` cell using standard `SELECT ... GROUP BY` syntax.
4. **Checkpoint:** Export the filtered table to Apache Arrow IPC or Parquet using `Glacier.Formats`.

## Module 2: Signal Processing & Hypothesis Testing (`Glacier.Sci`)

1. Open [`labs/02_sci_fft_and_stats_lab.glnb`](labs/02_sci_fft_and_stats_lab.glnb).
2. Design a 4th-order Butterworth low-pass filter and run zero-phase `FiltFilt` over pre-allocated `Span<double>` buffers.
3. Run `Fft.Forward` and `PeakFinder.FindPeaks` to recover dominant frequencies, then compare groups with `HypothesisTests.WelchTTest`.
4. **Checkpoint:** Verify steady-state heap allocation equals `0 B` via `GC.GetAllocatedBytesForCurrentThread()`.

## Module 3: Web Scraping & Classical Vision (`Glacier.Scrape` + `Glacier.Vision`)

1. Open [`labs/03_vision_and_scrape_lab.glnb`](labs/03_vision_and_scrape_lab.glnb).
2. Extract HTML tables and CSS-selected prices using `CompactHtmlDocument.Parse` and `CssSelectorEngine.Compile`.
3. Generate a synthetic `ImageBuffer<Rgb24>` scene, run `ColorConverter.Rgb24ToGray8`, `ImageFilters.GaussianBlur`, and `EdgeDetectors.Canny`, then count connected contours.
4. **Checkpoint:** Run `Glacier Vision Studio` and `Glacier Scrape Inspector` to inspect pipelines visually.

## Module 4: Full-Stack Jupyter Migration (`Glacier.Notebook` + `Glacier.Plot`)

1. Open [`labs/04_full_stack_python_migration.ipynb`](labs/04_full_stack_python_migration.ipynb) — a standard Jupyter v4.5 file that imports directly into `Glacier.Notebook`.
2. Combine scraped telemetry, `Polaris` DataFrames, `Sci` smoothing, and `Glacier.Plot` inline SVG charts via `Display(...)`.
3. **Checkpoint:** Export your completed notebook back to `.ipynb` and `.glnb`.
