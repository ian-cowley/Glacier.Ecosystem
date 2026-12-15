# Your First 15 Minutes with Glacier

![Getting Started Flow](assets/getting_started_flow.jpg)

You can go from a blank terminal to running pure C# columnar data pipelines, zero-allocation math, interactive notebooks, or local GGUF inference in under 15 minutes. No Python environment, conda setup, or external C++ runtime is required.

---

## 1. Install the .NET 10 SDK (3 Minutes)

Every repository in Glacier targets `.NET 10` (`net10.0`). Check whether `.NET 10` is already on your path:

```powershell
dotnet --version
```

If you need to install or upgrade on Windows, run:

```powershell
winget install Microsoft.DotNet.SDK.10
```

On Linux or macOS, install the `.NET 10` SDK from [dotnet.microsoft.com/download](https://dotnet.microsoft.com/download).

---

## 2. Pick Your Starting Package (2 Minutes)

Choose one entry point based on what you want to build today:

| If You Want To... | Start With | Install / Launch Command |
| :--- | :--- | :--- |
| Filter, join, and aggregate tabular data or Parquet v2 / Arrow IPC files | **[Glacier.Polaris](https://github.com/ian-cowley/Glacier.Polaris)** + **[Glacier.Formats](https://github.com/ian-cowley/Glacier.Formats)** (`v2.0.0`) | `dotnet add package Glacier.Polaris` |
| Run FFTs, Butterworth filters, statistics, or sparse solvers | **[Glacier.Sci](https://github.com/ian-cowley/Glacier.Sci)** | `dotnet add package Glacier.Sci` |
| Explore C#, SQL 2.0 (CTEs/windows), reactive widgets, and plots | **[Glacier.Notebook](https://github.com/ian-cowley/Glacier.Notebook)** (`v2.0.0`) | `git clone` + `dotnet run` (see Section 4) |
| Run local GGUF LLMs on CPU SIMD or CUDA/Vulkan/D3D12/HIP | **[Glacier.Inference](https://github.com/ian-cowley/Glacier.Inference)** | `dotnet add package Glacier.Inference` or `dotnet tool install --global Glacier.Inference.Cli` |

---

## 3. Run a 10-Line Example (5 Minutes)

Create a throwaway console app and add `Glacier.Polaris`:

```powershell
dotnet new console -n GlacierQuickstart
cd GlacierQuickstart
dotnet add package Glacier.Polaris
```

Replace `Program.cs` with this 10-line pipeline:

```csharp
using Glacier.Polaris;
using Glacier.Polaris.Data;

using var df = new DataFrame(new ISeries[]
{
    Utf8StringSeries.FromStrings("Region", new string?[] { "eu-north", "us-east", "eu-north", "ap-south" }),
    new Int32Series("Requests", new[] { 17_046, 14_200, 82_500, 11_800 })
});

DataFrame summary = df.GroupBy("Region").Agg(("Requests", "sum"), ("Requests", "count"));
Console.WriteLine(summary);
```

Run it with `dotnet run -c Release`. You now have an Apache Arrow-aligned columnar DataFrame running natively on `.NET 10` without GC-heavy row objects.

### Alternative: Run Local LLM Inference From the Terminal

If you picked `Glacier.Inference`, list your detected GPUs and SIMD capabilities, then stream a prompt from a local GGUF checkpoint:

```powershell
dotnet tool install --global Glacier.Inference.Cli
glacier-ai devices
glacier-ai run "models/Meta-Llama-3.1-8B-Instruct-Q4_K_M.gguf" "Explain quicksort in C#."
```

---

## 4. Try Interactive Notebooks Instead of Scripts (5 Minutes)

If you prefer cell-by-cell exploration similar to Jupyter, launch `Glacier.Notebook` directly from source and import any lab in [`training/labs/`](training/README.md):

```powershell
git clone https://github.com/ian-cowley/Glacier.Notebook.git
dotnet run --project Glacier.Notebook/src/Glacier.Notebook.App/Glacier.Notebook.App.csproj -c Release
```

Inside the app, click **Import `.ipynb` / `.glnb`** and open [`training/labs/01_polaris_and_sql_lab.glnb`](training/labs/01_polaris_and_sql_lab.glnb) to build a `DataFrame` in a C# cell and query it with CTEs and window functions in the next `Glacier.Sql 2.0` cell—with Roslyn IntelliSense, two-way widgets (`Slider`, `Dropdown`, `Toggle`, `TextInput`), and Reactive DAG execution keeping downstream cells synchronized.

---

## Where to Go Next

| Goal | Destination |
| :--- | :--- |
| Translate NumPy, Pandas, SciPy, PyTorch, or OpenCV idioms | [Python-to-Glacier Rosetta Stone](PYTHON_TO_GLACIER.md) |
| Choose between overlapping libraries (e.g., `Sci` vs `ML` vs `Tensor`) | [Package Decision Guide](DECISION_GUIDE.md) |
| Browse every repository grouped by pillar and dependency tier | [Repository Catalog](CATALOG.md) |
| Follow a structured multi-module curriculum with runnable labs | [4-Track Training Curriculum](training/README.md) |
| Study multi-package production architectures (GraphRAG, CV, clusters) | [End-to-End Use Cases](use-cases/README.md) |
