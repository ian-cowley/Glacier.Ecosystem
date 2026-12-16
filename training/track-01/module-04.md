# Module 4: Time-Series, Tabular ML & Interactive Notebooks

**Track:** [Track 1: Python to Glacier](../track_01_python_to_glacier.md) · **Module:** 4 of 4 · **Estimated Time:** 90 minutes  
**Packages:** [`Glacier.Chrono`](https://github.com/ian-cowley/Glacier.Chrono), [`Glacier.ML`](https://github.com/ian-cowley/Glacier.ML) (`v2.0.0`), [`Glacier.Plot`](https://github.com/ian-cowley/Glacier.Plot) (`v2.0.0`), [`Glacier.Notebook`](https://github.com/ian-cowley/Glacier.Notebook) (`v2.0.0`)  
**Companion Labs & Demos:** [`labs/04_full_stack_python_migration.ipynb`](../labs/04_full_stack_python_migration.ipynb) · [`labs/09_ml_and_chrono_lab.glnb`](../labs/09_ml_and_chrono_lab.glnb) · `Glacier.Chrono.Demo` · `Glacier.ML.Demo`

---

## 1. Why This Matters

In Python, recording high-rate telemetry, training gradient-boosted trees or K-Means, plotting millions of points, and exploring results in Jupyter notebooks requires at least four runtimes: a time-series store, Scikit-Learn or XGBoost, Matplotlib, and an IPython kernel communicating over ZeroMQ. Crossing those process and memory boundaries adds serialization tax and prevents sub-microsecond inference.

`Glacier.Chrono`, `Glacier.ML 2.0.0`, `Glacier.Plot 2.0.0`, and `Glacier.Notebook 2.0.0` run together inside a single `.NET 10` address space. Lock-free `HotRingBuffer<T>` structs ingest telemetry at millions of rows per second, `Glacier.ML 2.0.0` trains histogram GBDT (with GOSS, EFB, Fisher categorical splits, symmetric trees, CUDA/ROCm HIP kernels) directly over `Glacier.Polaris` float columns and computes `0.0 B/op` single-row predictions and `LinearTreeSHAP` attributions, `Glacier.Plot 2.0.0` downsamples 10M-point curves in `2.461 ms` via SIMD LTTB (plus `OhlcPlot`, `ContourPlot`, `Surface3DPlot`, and CUDA/ROCm HIP/Vulkan kernels), and `Glacier.Notebook 2.0.0` runs Roslyn C# + `Glacier.Sql 2.0` + SVG/PNG/JPEG/WebP plots in a Reactive DAG with Roslyn IntelliSense and two-way UI widgets.

---

## 2. Mental Model & Architecture

Unmanaged telemetry structs (`[ChronoTable]`) flow into cache-line-padded `HotRingBuffer<T>` slots (`PaddedCursor` 128B / `PaddedSequence` 64B) and compact into zone-map-indexed `.glacier` chunks using Delta-of-Delta timestamps and Gorilla/ALP floats. Tabular columns feed zero-copy `FeatureMatrix` wrappers in `Glacier.ML` (where trained trees flatten into contiguous `DecisionTreeNode[]` arrays), and `Figure` decimation kernels in `Glacier.Plot` render SVG/PNG outputs inline inside `Glacier.Notebook`.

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
    Ingest["HotRingBuffer<T>\n(128B Padded Cursors)"] --> Compact["[ChronoTable] Compactor\n(.glacier v3 + Zone Maps)"]
    Compact --> Polaris["Glacier.Polaris\n(Float32Series Columns)"]
    Polaris -->|Zero-Copy Wrap| FM["FeatureMatrix\n(Pinned / Columnar)"]
    FM --> ML["FastGradientBoostedClassifier / TreeSHAP\n(AVX-512, CUDA & ROCm/HIP COv5)"]
    Polaris --> Plot["Glacier.Plot 2.0 Figure\n(LTTB/GPU, OHLC, 3D -> SVG/PNG/WebP)"]
    Plot --> NB["Glacier.Notebook 2.0\n(Reactive DAG, IntelliSense, Widgets)"]
```

---

## 3. Guided Walkthrough: Time-Series, Scikit-Learn & Jupyter to Glacier C#

### Step A: Lock-Free Time-Series Ingest (`Glacier.Chrono`)

Annotate an unmanaged `struct` with `[ChronoTable]`, `[Timestamp]`, `[Metric]`, and `[Category]`. `Glacier.Chrono.Generator` emits strongly typed compactors and zone-map query engines at compile time with zero reflection:

```csharp
using System.Runtime.InteropServices;
using Glacier.Chrono.Storage;

[ChronoTable]
[StructLayout(LayoutKind.Sequential, Pack = 1)]
public struct SystemMetric
{
    [Timestamp] public long Time;
    [Metric] public float CpuTemp;
    [Category] public int ServerId;
}

var ringBuffer = new HotRingBuffer<SystemMetric>(capacity: 4_096);
long baseTicks = DateTime.UtcNow.Date.Ticks;

for (int i = 0; i < 1_000; i++)
{
    var row = new SystemMetric
    {
        Time = baseTicks + (i * TimeSpan.TicksPerSecond),
        CpuTemp = 45.0f + (i % 10) * 0.25f,
        ServerId = i % 4
    };
    ringBuffer.Write(in row);
}

long nextSequence = 0;
var compBuffers = new SystemMetricCompactorBuffers(maxBatchSize: 1_000);
SystemMetricCompactor.CompactBatch(ringBuffer, ref nextSequence, 1_000, "./chrono_data", compBuffers);

var queryBuffers = new SystemMetricQueryBuffers(maxBatchSize: 1_000);
double avg = SystemMetricQueryEngine.GetAverageCpuTempForServerId(
    "./chrono_data/chunk_0.glacier", targetServerId: 1, queryBuffers);
```

Run the bundled `Glacier.Chrono` demo:

```powershell
dotnet run --project Glacier.Chrono/samples/Glacier.Chrono.Demo/Glacier.Chrono.Demo.csproj -c Release
```

### Step B: Python Scikit-Learn vs. `Glacier.ML`

In Python, fitting GBDT or K-Means requires converting Pandas columns into NumPy arrays first:

```python
from sklearn.ensemble import GradientBoostingClassifier
from sklearn.cluster import KMeans

gbdt = GradientBoostingClassifier(n_estimators=40, max_depth=3).fit(X_scaled, y)
kmeans = KMeans(n_clusters=2).fit(df[["x", "y"]].to_numpy())
```

In `Glacier.ML 2.0.0`, `StandardScaler` + `FastGradientBoostedClassifier` run directly on a pinned `FeatureMatrix` (`0.2069 us` and `0.0 B/op` per single-row `PredictRawMargin` call; `515.16 ms` on RTX 4060 for `150k x 16` 30-tree GBDT), `TreeShapExplainer.ExplainRow` computes exact `LinearTreeSHAP` attributions in `60.094 us/row` (`0.0 B/op`, or `17.53 ms` `5.22x` GPU batch on RTX 4060 for 20k rows), and `PolarisExtensions` (`FitKMeans`, `FitRandomForest`, `FitPCA`) wrap non-null `Float32Series` columns in `Glacier.Polaris` zero-copy:

```csharp
using Glacier.ML.Core;
using Glacier.ML.Explainability;
using Glacier.ML.Interop;
using Glacier.ML.Preprocessing;
using Glacier.ML.Trees;
using Glacier.Polaris;
using Glacier.Polaris.Data;

using var features = new FeatureMatrix(rows: 512, cols: 2);
float[] labels = new float[512];
var rng = new Random(42);
for (int r = 0; r < 512; r++)
{
    float x = (float)(rng.NextDouble() * 2.0 - 1.0);
    float y = (float)(rng.NextDouble() * 2.0 - 1.0);
    features.SetValue(r, 0, x);
    features.SetValue(r, 1, y);
    labels[r] = (x + y > 0f) ? 1f : 0f;
}

var scaler = new StandardScaler();
scaler.Fit(features);
scaler.Transform(features);
var gbdt = new FastGradientBoostedClassifier(nEstimators: 24, maxDepth: 3, learningRate: 0.1);
gbdt.Fit(features, labels);

var shap = new TreeShapExplainer(gbdt);
double[] rowShap = new double[2];
shap.ExplainRow(features.GetRowSpan(0), rowShap); // 0.0 B/op

using var df = new DataFrame(new ISeries[]
{
    new Float32Series("x", new[] { 0.1f, 0.2f, 5.1f, 5.2f }),
    new Float32Series("y", new[] { 0.0f, 0.1f, 5.0f, 5.3f })
});
var kmeans = df.FitKMeans(["x", "y"], k: 2);
```

Run the bundled `Glacier.ML` demo:

```powershell
dotnet run --project Glacier.ML/samples/Glacier.ML.Demo/Glacier.ML.Demo.csproj -c Release
```

### Step C: Plotting & Reactive Notebooks (`Glacier.Plot 2.0.0` + `Glacier.Notebook 2.0.0`)

`Glacier.Plot 2.0.0` reads contiguous float arrays or `Glacier.Polaris` columns directly via `Figure.PlotSignal`, `Figure.PlotLine`, `OhlcPlot`, `CandlestickPlot`, `ContourPlot`, and `Surface3DPlot`, downsampling large series with `LttbKernels` (`2.461 ms` for `10M -> 1,920 px`), `MinMaxKernels` (`1.685 ms`), or `GpuPlotAccelerator` (CUDA, AMD ROCm/HIP, Vulkan), and updating streaming traces in-place (`SignalPlot.UpdateData` at `0.007 ms/op`, `0 B` alloc):

```csharp
using Glacier.Plot.Core;
using Glacier.Plot.Figures;

using var fig = new Figure { Title = "Telemetry Trace", Theme = PlotTheme.Dark };
fig.XAxis.Label = "Sample";
fig.YAxis.Label = "CpuTemp (C)";
fig.PlotSignal(temps, xStart: 0f, xStep: 1f, label: "Temp", color: Colors.Cyan);
fig.SaveSvg("trace.svg", width: 760, height: 380);
fig.SaveWebp("trace.webp", width: 760, height: 380);
```

Open `Glacier.Notebook 2.0.0` and import [`labs/04_full_stack_python_migration.ipynb`](../labs/04_full_stack_python_migration.ipynb) or [`labs/09_ml_and_chrono_lab.glnb`](../labs/09_ml_and_chrono_lab.glnb):

```powershell
dotnet run --project Glacier.Notebook/src/Glacier.Notebook.App/Glacier.Notebook.App.csproj -c Release
```

Inside `Glacier.Notebook 2.0.0`, `CellDependencyAnalyzer` (`0.163 ms`) automatically cascades edits across downstream C#, `Glacier.Sql 2.0`, and `Plot` cells in a topological DAG (with opt-in `Linear` mode), `RoslynLanguageService` provides completions (`Ctrl+Space`) and Hover QuickInfo (`Ctrl+I`), two-way widgets (`Slider`, `Dropdown`, `Toggle`, `TextInput`) bind directly to `@sql` parameters, calling `Display(fig)` renders `Figure` charts inline as vector SVG (`0.205 ms` in `Glacier.Notebook.Benchmarks`) or lossless WebP/JPEG/PNG, and `File -> Export` saves round-trippable `.glnb` (`2.0`) or Jupyter `.ipynb` v4.5 notebooks.

---

## 4. Common Pitfalls & Debugging

1. **Passing a nullable `Float32Series` without setting `PolarisNullHandling`:** `PolarisExtensions.ToFeatureMatrix` rejects null values by default so silent NaNs never corrupt training weights (or train `FastGradientBoostedClassifier` directly with learned `NaN` branch routing). Pass an explicit `PolarisNullHandling` policy or drop/fill nulls with `DataFrame.DropNulls` / `FillNull` first.
2. **Omitting `[StructLayout(LayoutKind.Sequential, Pack = 1)]` on `[ChronoTable]` structs:** Unpacked CLR struct padding breaks direct binary block assumptions. Keep sequential `Pack = 1` layout with a single `long` `[Timestamp]` member.
3. **Forcing `GpuTarget.Nvidia` or `GpuTarget.Amd` on CPU-only `Glacier.ML` models:** `KMeans`, `FastGradientBoostedClassifier`, `TreeShapExplainer` batching, and `GpuMlAccelerator` support CUDA PTX and AMD ROCm/HIP COv5 offload via `Glacier.Gpu 2.0.0`. Explicit GPU targets throw loudly (`PlatformNotSupportedException`) when hardware is absent rather than silently falling back to CPU; pass `GpuTarget.Auto` for portable code.
4. **Creating cyclic dependencies in Reactive DAG notebooks:** `CellDependencyAnalyzer` rejects mutual variable writes across cells with `DAG0001`. Keep each variable owned by one upstream producer cell or switch the toolbar toggle to `Linear` execution mode when running legacy sequential scripts.

---

## 5. Hands-On Exercise

Write a small console snippet that generates `256` telemetry ticks (`TimestampTicks`, `CpuLoad`, `MemRatio`), pushes them through `HotRingBuffer<T>` (`TryReadBatch`), loads `CpuLoad` and `MemRatio` into two `Float32Series` columns in a `Glacier.Polaris.DataFrame`, clusters the DataFrame into `k = 2` regimes via `df.FitKMeans`, and renders `CpuLoad` as a dark-theme `Figure` saved to `telemetry.svg`.

<details>
<summary>Worked Solution</summary>

```csharp
using System.Runtime.InteropServices;
using Glacier.Chrono.Storage;
using Glacier.ML.Interop;
using Glacier.Plot.Core;
using Glacier.Plot.Figures;
using Glacier.Polaris;
using Glacier.Polaris.Data;

[StructLayout(LayoutKind.Sequential, Pack = 1)]
public struct NodeTick
{
    public long TimestampTicks;
    public float CpuLoad;
    public float MemRatio;
}

var ring = new HotRingBuffer<NodeTick>(capacity: 256);
long t0 = DateTime.UtcNow.Ticks;
for (int i = 0; i < 256; i++)
{
    bool busy = i >= 128;
    var row = new NodeTick
    {
        TimestampTicks = t0 + i * TimeSpan.TicksPerSecond,
        CpuLoad = busy ? 0.82f + (i % 5) * 0.02f : 0.14f + (i % 5) * 0.01f,
        MemRatio = busy ? 0.75f : 0.25f
    };
    ring.Write(in row);
}

var batch = new NodeTick[256];
ring.TryReadBatch(0, batch);
ring.CommitReadProgress(255);

float[] cpu = new float[256];
float[] mem = new float[256];
for (int i = 0; i < 256; i++)
{
    cpu[i] = batch[i].CpuLoad;
    mem[i] = batch[i].MemRatio;
}

using var df = new DataFrame(new ISeries[]
{
    new Float32Series("cpu", cpu),
    new Float32Series("mem", mem)
});
var kmeans = df.FitKMeans(["cpu", "mem"], k: 2);
Console.WriteLine($"Clustered {df.RowCount} ticks into {kmeans.K} regimes.");

using var fig = new Figure { Title = "Clustered CPU Load", Theme = PlotTheme.Dark };
fig.XAxis.Label = "Tick";
fig.YAxis.Label = "CPU Load";
fig.PlotSignal(cpu, xStart: 0f, xStep: 1f, label: "CPU", color: Colors.Cyan);
fig.SaveSvg("telemetry.svg", width: 760, height: 380);
```

</details>

---

## 6. Self-Check

1. How does `HotRingBuffer<T>.TryWrite` prevent an unpopulated slot from poisoning consumers if a writer times out or cancels?
<details>
<summary>Answer</summary>
`TryWrite` validates remaining capacity and prior-lap slot publication (`Volatile.Read` on `_writeSequences`) before executing `Interlocked.CompareExchange` on `_writeCursor`, so timeouts and cancellations exit before claiming a sequence number.
</details>

2. Why can `FastGradientBoostedClassifier.PredictRawMargin` run single-row inference with `0.0 B/op` heap allocation?
<details>
<summary>Answer</summary>
During fitting, trees are packed into a contiguous `DecisionTreeNode[]` value-type array using integer child indices and feature thresholds, so single-row inference traverses flat array offsets without allocating nodes or objects.
</details>

3. What happens when you export a `Glacier.Notebook` session as `.ipynb`?
<details>
<summary>Answer</summary>
`NotebookSerializer` writes standard Jupyter `nbformat 4.5` JSON via source-generated `System.Text.Json`, keeping `.NET (C#)` kernelspec metadata and cell outputs intact for round-tripping.
</details>

---

**Navigation:** [Previous: Module 3 — Zero-Alloc HTML Scraping & Classical Vision](module-03.md) · [Track 1 Overview](../track_01_python_to_glacier.md) · [Next Track: Track 2 — Enterprise AI & GraphRAG](../track_02_enterprise_ai_rag.md)
