# Python-to-Glacier Rosetta Stone

![From Fragmented Python Silos to Unified Glacier](assets/python_to_glacier.jpg)

Use this mapping when migrating workflows, notebooks, or production services from Python to pure C# `.NET 10`. If you have not installed `.NET 10` yet, start with [Your First 15 Minutes with Glacier](GETTING_STARTED.md), then work through [Track 1: Python to Glacier](training/track_01_python_to_glacier.md).

---

## Complete Library Mapping

| Python Tool / Library | Glacier C# Equivalent | Key Architectural Upgrade |
| :--- | :--- | :--- |
| **Pandas / Polars** | [`Glacier.Polaris`](https://github.com/ian-cowley/Glacier.Polaris) | Native Arrow columns + SIMD predicates with zero GIL overhead |
| **DuckDB / SQLite** | [`Glacier.Sql`](https://github.com/ian-cowley/Glacier.Sql) + [`Glacier.Storage`](https://github.com/ian-cowley/Glacier.Storage) | Pure managed T-SQL + Clock-Pro WAL without `e_sqlite3.dll` |
| **PyArrow / FastParquet** | [`Glacier.Formats`](https://github.com/ian-cowley/Glacier.Formats) | Zero-copy Arrow IPC and Parquet v1 with SIMD FastLanes |
| **NumPy** | [`Glacier.Tensor`](https://github.com/ian-cowley/Glacier.Tensor) | Strided N-dimensional arrays + `Vector512` / GPU kernels |
| **SciPy** | [`Glacier.Sci`](https://github.com/ian-cowley/Glacier.Sci) | `0 B` steady-state FFT, filters, stats, ODEs, splines, sparse solvers |
| **Scikit-Learn** | [`Glacier.ML`](https://github.com/ian-cowley/Glacier.ML) | Cache-aligned GBDT, Random Forest, PCA, K-Means over `Polaris` |
| **PyTorch / TensorFlow / Keras** | [`Glacier.Tensor`](https://github.com/ian-cowley/Glacier.Tensor) + [`Glacier.Data`](https://github.com/ian-cowley/Glacier.Data) | Reverse-mode autograd, AMP, and Keras-style training loops |
| **ONNX Runtime / TFLite** | [`Glacier.Onnx`](https://github.com/ian-cowley/Glacier.Onnx) | Native AOT pure C# parser and SIMD INT8 execution |
| **OpenCV** | [`Glacier.Vision`](https://github.com/ian-cowley/Glacier.Vision) | Pooled `ImageBuffer<T>`, SIMD filters, Canny, FAST/ORB, optical flow |
| **Matplotlib** | [`Glacier.Plot`](https://github.com/ian-cowley/Glacier.Plot) | 60–120 FPS plotting on 10M+ points via SIMD LTTB decimation |
| **Seaborn** | [`Glacier.StatsViz`](https://github.com/ian-cowley/Glacier.StatsViz) | Statistical grammar, Gaussian KDE, violin, and ridge plots |
| **BeautifulSoup / Scrapy / Selenium** | [`Glacier.Scrape`](https://github.com/ian-cowley/Glacier.Scrape) | `0 B` `Span` HTML5 tokenizer, CSS selectors, polite crawler, CLI |
| **Jupyter Notebook** | [`Glacier.Notebook`](https://github.com/ian-cowley/Glacier.Notebook) | Persistent Roslyn C# + SQL + Markdown IDE with `.ipynb` v4.5 I/O |
| **vLLM / Ollama / llama.cpp** | [`Glacier.Inference`](https://github.com/ian-cowley/Glacier.Inference) + [`Glacier.Serve`](https://github.com/ian-cowley/Glacier.Serve) | PagedAttention + continuous batching + Native AOT HTTP |
| **Unsloth / PEFT / TRL** | [`Glacier.Tune`](https://github.com/ian-cowley/Glacier.Tune) + [`Glacier.Quant`](https://github.com/ian-cowley/Glacier.Quant) | In-VRAM LoRA, DPO, AWQ/GPTQ calibration, and GGUF fusion |
| **LangChain / LlamaIndex** | [`Glacier.Rag`](https://github.com/ian-cowley/Glacier.Rag) + [`Glacier.Agent`](https://github.com/ian-cowley/Glacier.Agent) + [`Glacier.Bundle`](https://github.com/ian-cowley/Glacier.Bundle) | Single-process GraphRAG, MCP transport, and token budgeting |
| **ChromaDB / Pinecone / FAISS** | [`Glacier.Vector`](https://github.com/ian-cowley/Glacier.Vector) + [`Glacier.MemEx`](https://github.com/ian-cowley/Glacier.MemEx) | AVX-512 HNSW/IVF-PQ search and ACT-R episodic decay |
| **Neo4j / NetworkX** | [`Glacier.Graph`](https://github.com/ian-cowley/Glacier.Graph) | Memory-mapped Forward Star CSR without per-node objects |
| **Ray / Dask** | [`Glacier.Cluster`](https://github.com/ian-cowley/Glacier.Cluster) | Arrow IPC shuffle bus, DAG scheduler, and Ring AllReduce |
| **FastAPI / Flask** | [`Glacier.Serve`](https://github.com/ian-cowley/Glacier.Serve) + ASP.NET Core | SIMD HTTP parser + OpenAI / KServe v2 inference endpoints |
| **Tkinter / PyQt / PySide** | [`Glacier.Desktop`](https://github.com/ian-cowley/Glacier.Desktop) / `Photino.Blazor` / `Avalonia` | Hardware-accelerated desktop UIs with `<15 ms` startup |
| **ReportLab / WeasyPrint** | [`tinypdf-csharp`](https://github.com/ian-cowley/tinypdf-csharp) + [`Glacier.Graphics`](https://github.com/ian-cowley/Glacier.Graphics) | 20,000+ vector PDFs/sec with pooled memory buffers |
| **Ripgrep (`rg`)** | [`Glacier.Grep`](https://github.com/ian-cowley/Glacier.Grep) | Memory-mapped SIMD UTF-8 search + Native AOT MCP server |

---

## Side-by-Side Code Examples

### 1. DataFrames & Filtering (`Polars` -> `Glacier.Polaris`)

```python
# Python (Polars)
import polars as pl
df = pl.DataFrame({"symbol": ["AAPL", "MSFT", "NVDA"], "price": [190.2, 420.5, 138.0]})
high = df.filter(pl.col("price") > 150.0)
```

```csharp
// C# (Glacier.Polaris)
using Glacier.Polaris;

var df = DataFrame.FromColumns(
    Column.From("symbol", new[] { "AAPL", "MSFT", "NVDA" }),
    Column.From("price", new[] { 190.2, 420.5, 138.0 }));
var high = df.Filter(Col("price") > 150.0);
```

### 2. Scientific Signal Processing (`SciPy` -> `Glacier.Sci`)

```python
# Python (SciPy)
from scipy.fft import rfft
from scipy.signal import butter, filtfilt
b, a = butter(4, 0.25)
clean = filtfilt(b, a, signal)
spectrum = rfft(clean)
```

```csharp
// C# (Glacier.Sci — zero steady-state allocations)
using Glacier.Sci.Signal;

var sections = DigitalFilters.DesignButterworthLowPass(order: 4, normalizedCutoff: 0.25);
DigitalFilters.FiltFilt(signal, clean, sections, scratch);
Fft.Forward(clean, imagScratch); // In-place Radix-2 / Bluestein
```

### 3. Computer Vision Pipeline (`OpenCV` -> `Glacier.Vision`)

```python
# Python (OpenCV)
import cv2
gray = cv2.cvtColor(rgb, cv2.COLOR_RGB2GRAY)
blur = cv2.GaussianBlur(gray, (5, 5), 1.2)
edges = cv2.Canny(blur, 50, 150)
```

```csharp
// C# (Glacier.Vision — pooled buffers, 0 B steady-state)
using Glacier.Vision.Color;
using Glacier.Vision.Filters;
using Glacier.Vision.Edges;

ColorConverter.Rgb24ToGray8(rgb.View, gray.View);
ImageFilters.GaussianBlur(gray.View, blur.View, radius: 2, sigma: 1.2f, scratch);
EdgeDetectors.Canny(blur.View, edges.View, lowThreshold: 50, highThreshold: 150, scratch);
```

### 4. HTML Extraction (`BeautifulSoup` -> `Glacier.Scrape`)

```python
# Python (BeautifulSoup)
from bs4 import BeautifulSoup
soup = BeautifulSoup(html, "html.parser")
prices = [el.get_text(strip=True) for el in soup.select("div.card > span.price")]
```

```csharp
// C# (Glacier.Scrape — SoA DOM + compiled selector)
using Glacier.Scrape.Dom;
using Glacier.Scrape.Selectors;

var doc = CompactHtmlDocument.Parse(html);
var selector = CssSelectorEngine.Compile("div.card > span.price");
foreach (int nodeId in selector.Select(doc))
{
    Console.WriteLine(doc.GetInnerText(nodeId));
}
```
