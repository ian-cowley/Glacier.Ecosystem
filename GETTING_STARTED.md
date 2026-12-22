# Your First 15 Minutes with Glacier

![Getting Started Flow](assets/getting_started_flow.jpg)

You can go from a blank terminal to running pure C# columnar pipelines, T-SQL 2.0 queries, Opset 21–23 ONNX graphs, retained desktop layouts, or local GGUF inference in under 15 minutes. No Python virtualenv, conda solver, or 2 GB native runtime wrapper stands between your code and the CPU or GPU.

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

Choose one entry point based on what you want to ship today:

| If You Want To... | Start With | Install / Launch Command |
| :--- | :--- | :--- |
| Filter, join, and store Arrow columns or Parquet v2 (`Zstd`/Bloom) | **[Glacier.Polaris](https://github.com/ian-cowley/Glacier.Polaris)** (`v1.2.11`) + **[Glacier.Formats](https://github.com/ian-cowley/Glacier.Formats)** (`v2.1.0`) | `dotnet add package Glacier.Polaris` & `dotnet add package Glacier.Formats` |
| Query `DataFrame`s and files with CTEs and window functions | **[Glacier.Sql](https://github.com/ian-cowley/Glacier.Sql)** (`v2.0.0`) | `dotnet add package Glacier.Sql` |
| Train histogram GBDTs (GOSS/EFB) with `0.0 B/op` TreeSHAP | **[Glacier.ML](https://github.com/ian-cowley/Glacier.ML)** (`v2.1.0`) | `dotnet add package Glacier.ML` |
| Run Opset 21–23 ONNX, `MatMulNBits`, and `0 B` `ExecutionWorkspace` | **[Glacier.Onnx](https://github.com/ian-cowley/Glacier.Onnx)** (`v2.1.0`) | `dotnet add package Glacier.Onnx` |
| Build Native AOT Flexbox/Grid UIs with D3D12/Vulkan swapchains | **[Glacier.Desktop](https://github.com/ian-cowley/Glacier.Desktop)** (`v2.0.0`) | `dotnet add package Glacier.Desktop` |
| Run SIMD/GPU image filters, 3D stereo, and neural CV (`YOLO`/`OCR`) | **[Glacier.Vision](https://github.com/ian-cowley/Glacier.Vision)** (`v2.1.0`) | `dotnet add package Glacier.Vision` (or `Glacier.Vision.Neural`) |
| Explore C#, SQL 2.0, reactive widgets, and live plots | **[Glacier.Notebook](https://github.com/ian-cowley/Glacier.Notebook)** (`v2.0.0`) | `git clone` + `dotnet run` (see Section 4) |
| Run local GGUF LLMs on CPU SIMD or CUDA/Metal 4/Vulkan/D3D12/HIP/XDNA 2 | **[Glacier.Inference](https://github.com/ian-cowley/Glacier.Inference)** (`v1.16.0`) | `dotnet add package Glacier.Inference` or `dotnet tool install --global Glacier.Inference.Cli` |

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

Run it with `dotnet run -c Release`. You now have an Apache Arrow-aligned columnar DataFrame running natively on `.NET 10` without GC-heavy row objects—and without waiting five minutes for a container image to build.

### Alternative A: Run `Glacier.Onnx 2.1` (`0 B` Steady State)

If you picked `Glacier.Onnx`, swap the package reference to `Glacier.Onnx` and compile an in-memory Opset 21–23 graph in eight lines:

```csharp
using Glacier.Onnx.Ir;
using Glacier.Onnx.Runtime;

using var graph = new GlacierGraph { Name = "quickstart_mlp" };
graph.Inputs.Add(new GlacierValueInfo { Name = "x", DataType = GlacierDataType.Float32, Shape = [1, 2] });
graph.Outputs.Add(new GlacierValueInfo { Name = "y", DataType = GlacierDataType.Float32, Shape = [1, 2] });
graph.Initializers["w"] = GlacierTensor.FromFloats("w", [1.0f, -0.5f, 0.5f, 1.5f], 2, 2);
var mm = new GlacierNode { Name = "mm", OpType = GlacierOpType.MatMul };
mm.Inputs.AddRange(["x", "w"]);
mm.Outputs.Add("y");
graph.Nodes.Add(mm);

using var session = GraphSession.Compile(graph);
Span<float> output = stackalloc float[2];
session.Run([2.0f, 4.0f], output, session.CreateWorkspace());
Console.WriteLine($"Outputs: {output[0]:F2}, {output[1]:F2}");
```

### Alternative B: Run Local LLM Inference From the Terminal

If you picked `Glacier.Inference`, list your detected GPUs and SIMD capabilities, then stream a prompt from a local GGUF checkpoint:

```powershell
dotnet tool install --global Glacier.Inference.Cli
glacier-ai devices
glacier-ai run "models/Meta-Llama-3.1-8B-Instruct-Q4_K_M.gguf" "Explain quicksort in C#."
```

---

## 4. Try Interactive Notebooks Instead of Scripts (5 Minutes)

If you prefer cell-by-cell exploration without juggling tabs between a terminal and a browser, launch `Glacier.Notebook` directly from source and import any lab in [`training/labs/`](training/README.md):

```powershell
git clone https://github.com/ian-cowley/Glacier.Notebook.git
dotnet run --project Glacier.Notebook/src/Glacier.Notebook.App/Glacier.Notebook.App.csproj -c Release
```

Inside the app, click **Import `.ipynb` / `.glnb`** and open [`training/labs/01_polaris_and_sql_lab.glnb`](training/labs/01_polaris_and_sql_lab.glnb) to build a `DataFrame` in a C# cell and query it with CTEs and window functions in the next `Glacier.Sql 2.0` cell—with Roslyn IntelliSense, two-way widgets (`Slider`, `Dropdown`, `Toggle`, `TextInput`), and Reactive DAG execution keeping downstream cells synchronized across all 14 ecosystem labs.

---

## Where to Go Next

| Goal | Destination |
| :--- | :--- |
| Translate NumPy, Pandas, SciPy, PyTorch, or OpenCV idioms | [Python-to-Glacier Rosetta Stone](PYTHON_TO_GLACIER.md) |
| Choose between overlapping libraries (e.g., `Sci` vs `ML` vs `Tensor`) | [Package Decision Guide](DECISION_GUIDE.md) |
| Browse every repository grouped by pillar and dependency tier | [Repository Catalog](CATALOG.md) |
| Follow a structured multi-module curriculum with 14 runnable labs | [5-Track Training Curriculum](training/README.md) |
| Study multi-package production architectures (GraphRAG, CV, clusters) | [End-to-End Use Cases](use-cases/README.md) |
