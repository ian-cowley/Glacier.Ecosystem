# Python-to-Glacier Rosetta Stone

![From Fragmented Python Silos to Unified Glacier](assets/python_to_glacier.jpg)

Use this mapping when migrating workflows, notebooks, or production services from Python to pure C# `.NET 10`. If you have not installed `.NET 10` yet, start with [Your First 15 Minutes with Glacier](GETTING_STARTED.md), then work through [Track 1: Python to Glacier](training/track_01_python_to_glacier.md).

---

## Complete Library Mapping

| Python Tool / Library | Glacier C# Equivalent | Key Architectural Upgrade |
| :--- | :--- | :--- |
| **Pandas / Polars** | [`Glacier.Polaris`](https://github.com/ian-cowley/Glacier.Polaris) | Native Arrow columns + SIMD predicates with zero GIL overhead |
| **DuckDB / SQLite** | [`Glacier.Sql`](https://github.com/ian-cowley/Glacier.Sql) (`v2.0.0`) + [`Glacier.Storage`](https://github.com/ian-cowley/Glacier.Storage) (`v1.3.0`) | Managed T-SQL (`WITH` CTEs, window functions, set ops, range joins, direct Parquet/CSV/IPC queries) + Clock-Pro WAL without `e_sqlite3.dll` |
| **PyArrow / FastParquet** | [`Glacier.Formats`](https://github.com/ian-cowley/Glacier.Formats) (`v2.1.0`) | Zero-reflection Parquet v1 & v2 (`DATA_PAGE_V2`, `Zstd`, `DeltaBinaryPacked`, `ByteStreamSplit`, Bloom pruning), standard Arrow IPC (`ARROW1`), Compact IPC v2, 64-bit FastLanes, ARM64 NEON |
| **NumPy** | [`Glacier.Tensor`](https://github.com/ian-cowley/Glacier.Tensor) (`v2.1.0`) | Strided N-dimensional arrays (`Half`/`BFloat16`/`Float32`/`Float64`) + AVX-512 / ARM64 NEON / CUDA / Metal 4 / ROCm HIP / Vulkan / D3D12 |
| **SciPy** | [`Glacier.Sci`](https://github.com/ian-cowley/Glacier.Sci) (`v1.1.0`) | `0 B` steady-state FFT, filters, stats, ODEs, splines, sparse solvers (AVX-512 & ARM64 NEON) |
| **Scikit-Learn / XGBoost / SHAP** | [`Glacier.ML`](https://github.com/ian-cowley/Glacier.ML) (`v2.1.0`) | Histogram GBDT (GOSS, EFB, symmetric trees), `0.0 B/op` `LinearTreeSHAP`, `ElasticNet`, `Hdbscan`, `Extended IsolationForest`, `Umap`/`TSne`, CUDA, ROCm/HIP & Apple Metal 4 |
| **PyTorch / TensorFlow / Keras** | [`Glacier.Tensor`](https://github.com/ian-cowley/Glacier.Tensor) (`v2.1.0`) + [`Glacier.Data`](https://github.com/ian-cowley/Glacier.Data) (`v2.0.0`) | Reverse-mode autograd, `FlashAttentionKernels`, `CheckpointScope`, `ShardedParquetDataset`, `WebDataset`, `GlacierModel` `AMP`/`GradScaler`, `FsdpShardGroup` |
| **ONNX Runtime / TFLite** | [`Glacier.Onnx`](https://github.com/ian-cowley/Glacier.Onnx) (`v2.1.0`) | Native AOT Opset 21–23 runtime, `0 B` `ExecutionWorkspace`, `MatMulNBits` INT4, GQA, and `Glacier.Onnx.Gpu` (CUDA, Metal 4, ROCm/HIP, Vulkan, DirectML) |
| **OpenCV** | [`Glacier.Vision`](https://github.com/ian-cowley/Glacier.Vision) (`v2.1.0`) | Pooled `ImageBuffer<T>`, SIMD filters/Canny/ORB, 3D calibration/PnP/StereoSGBM, `Glacier.Vision.Gpu` (CUDA/Metal 4/HIP/Vulkan/D3D12), `Glacier.Vision.Neural`, `Glacier.Vision.Video` |
| **Matplotlib / Seaborn / Plotly** | [`Glacier.Plot`](https://github.com/ian-cowley/Glacier.Plot) (`v2.1.0`) | 60–120 FPS plotting (`SignalPlot`, `OhlcPlot`, `CandlestickPlot`, `ContourPlot`, `Surface3DPlot`), CUDA/Metal 4/ROCm HIP/Vulkan LTTB/MinMax/KDE, interactive `Pan`/`ZoomAt`/`HitTest` |
| **BeautifulSoup / Scrapy / Playwright-lite** | [`Glacier.Scrape`](https://github.com/ian-cowley/Glacier.Scrape) (`v2.0.0`) | `0 B` `Span` HTML5 tokenizer, SoA DOM, readability `ContentExtractor`, `HtmlToMarkdownConverter`, `SitemapParser`/`FeedParser`, `PersistentCrawlFrontier`, `CdpPageRenderer` |
| **PyPDF / pdfplumber / pdfminer** | [`Glacier.Pdf`](https://github.com/ian-cowley/Glacier.Pdf) | Native AOT PDF/HTML text extractor + visual `/ToUnicode` glyph recovery |
| **Jupyter / Marimo** | [`Glacier.Notebook`](https://github.com/ian-cowley/Glacier.Notebook) (`v2.0.0`) | Reactive DAG (`CellDependencyAnalyzer`), Roslyn IntelliSense/QuickInfo, two-way widgets, `Glacier.Sql 2.0`, and `.glnb`/`.ipynb` v4.5 I/O |
| **CuPy / PyCUDA** | [`Glacier.Gpu`](https://github.com/ian-cowley/Glacier.Gpu) (`v2.1.0`) | Unified `GpuBuffer<T>`, `DeviceSync`, `HsacoBundle` COv5, `CudaGraphExecutor`, `PersistentRingBuffer`, `VulkanMegaArena` + BDA, `D3D12TransferContext`, Apple Metal 4 UMA |
| **vLLM / Ollama / llama.cpp** | [`Glacier.Inference`](https://github.com/ian-cowley/Glacier.Inference) (`v1.16.0`) + [`Glacier.Serve`](https://github.com/ian-cowley/Glacier.Serve) (`v1.12.0`) | PagedAttention + continuous batching + Native AOT HTTP across CUDA, Metal 4, Vulkan, HIP & XDNA 2 NPU |
| **Unsloth / PEFT / TRL** | [`Glacier.Tune`](https://github.com/ian-cowley/Glacier.Tune) (`v1.10.0`) + [`Glacier.Quant`](https://github.com/ian-cowley/Glacier.Quant) (`v1.7.0`) | In-VRAM LoRA (CUDA, HIP, Metal 4), DPO, AWQ/GPTQ calibration, and GGUF fusion |
| **LangChain / LlamaIndex** | [`Glacier.Rag`](https://github.com/ian-cowley/Glacier.Rag) + [`Glacier.Agent`](https://github.com/ian-cowley/Glacier.Agent) (`v1.12.0`) + [`Glacier.Bundle`](https://github.com/ian-cowley/Glacier.Bundle) | Single-process GraphRAG, OS-sandboxed MCP transport, and token budgeting |
| **ChromaDB / Pinecone / FAISS / DiskANN** | [`Glacier.Vector`](https://github.com/ian-cowley/Glacier.Vector) (`v2.1.0`) + [`Glacier.MemEx`](https://github.com/ian-cowley/Glacier.MemEx) (`v1.6.3`) | AVX-512 HNSW, `VamanaVectorIndex`, `Int4QuantizedIndex`, `CsvSvdMipsIndex`, `SearchFiltered`, CUDA/Metal 4/ROCm HIP/Vulkan scans, ACT-R decay |
| **Neo4j / NetworkX** | [`Glacier.Graph`](https://github.com/ian-cowley/Glacier.Graph) | Memory-mapped Forward Star CSR without per-node objects |
| **Ray / Dask** | [`Glacier.Cluster`](https://github.com/ian-cowley/Glacier.Cluster) (`v1.5.0`) | Arrow IPC shuffle bus, DAG scheduler, Ring AllReduce, and SIMD/NEON quantization |
| **FastAPI / Flask** | [`Glacier.Serve`](https://github.com/ian-cowley/Glacier.Serve) (`v1.12.0`) + ASP.NET Core | SIMD HTTP parser + OpenAI / KServe v2 inference endpoints |
| **Tkinter / PyQt / PySide** | [`Glacier.Desktop`](https://github.com/ian-cowley/Glacier.Desktop) (`v2.0.0`) / `Photino.Blazor` / `Avalonia` | Dual-path `IGpuSwapchain` (D3D12/Vulkan/Metal), Flexbox/Grid, `OpenTypeShaper`, widget kit, `1M`-row grid |
| **Kivy / Flutter / React Native** | [`Glacier.Mobile`](https://github.com/ian-cowley/Glacier.Mobile) (`v2.0.0`) | Native AOT mobile UI, 32B SPSC `TouchRingBuffer`, `VulkanMobileSwapchain`, `GlacierOnnxEdgeRunner` |
| **Pygame / Brax** | [`Glacier.Game`](https://github.com/ian-cowley/Glacier.Game) (`v2.1.0`) | Parallel 256-bit ECS, BVH/CCD/XPBD physics, D3D12/Vulkan `GpuSpriteRenderer`, CUDA/Metal 4/HIP/Vulkan RL bridge |
| **Pillow / Cairo / ReportLab** | [`Glacier.Graphics`](https://github.com/ian-cowley/Glacier.Graphics) (`v2.1.0`) | Pure managed 2D vector engine, `OpenTypeShaper`, PNG/JPEG/WebP codecs, `SvgGraphicsCanvas`, `GpuTileComputeRasterizer`, PDF 1.7 |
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
using Glacier.Polaris.Data;

using var df = new DataFrame(new ISeries[]
{
    Utf8StringSeries.FromStrings("symbol", new[] { "AAPL", "MSFT", "NVDA" }),
    new Float64Series("price", new[] { 190.2, 420.5, 138.0 })
});
using var high = df.Filter(Expr.Col("price") > 150.0);
```

### 2. Scientific Signal Processing (`SciPy` -> `Glacier.Sci`)

```python
# Python (SciPy)
from scipy.fft import rfft
from scipy.signal import butter, filtfilt
sos = butter(4, 20.0, btype="low", fs=500.0, output="sos")
clean = filtfilt(sos, signal)
spectrum = rfft(clean)
```

```csharp
// C# (Glacier.Sci — zero steady-state allocations)
using Glacier.Sci.Signal;

BiquadSection[] sos = DigitalFilters.ButterworthLowPass(4, cutoffHz: 20.0, sampleRateHz: 500.0);
DigitalFilters.FiltFilt(signal, sos, clean);
Fft.Forward(clean, imagScratch); // In-place Radix-2 / Bluestein
```

### 3. Computer Vision Pipeline (`OpenCV` -> `Glacier.Vision 2.1.0`)

```python
# Python (OpenCV)
import cv2
gray = cv2.cvtColor(rgb, cv2.COLOR_RGB2GRAY)
blur = cv2.GaussianBlur(gray, (5, 5), 1.2)
edges = cv2.Canny(blur, 50, 150)
```

```csharp
// C# (Glacier.Vision 2.1.0 — pooled buffers, 0 B steady-state, WebP/JPEG codecs)
using Glacier.Vision.Color;
using Glacier.Vision.Edges;
using Glacier.Vision.Filters;
using Glacier.Vision.Io;

ColorConverter.Rgb24ToGray8(rgb.AsReadOnlyView(), gray.AsView());
ImageFilters.GaussianBlur(gray.AsReadOnlyView(), blur.AsView(), sigma: 1.2f);
EdgeDetectors.Canny(blur.AsReadOnlyView(), edges.AsView(), lowThreshold: 50f, highThreshold: 150f);
byte[] webpBytes = ImageCodecBridge.EncodeWebP(edges.AsReadOnlyView());
```

### 4. HTML & RAG Markdown Extraction (`BeautifulSoup` -> `Glacier.Scrape 2.0.0`)

```python
# Python (BeautifulSoup)
from bs4 import BeautifulSoup
soup = BeautifulSoup(html, "html.parser")
prices = [el.get_text(strip=True) for el in soup.select("div.card > span.price")]
```

```csharp
// C# (Glacier.Scrape 2.0.0 — SoA DOM, compiled selector, RAG Markdown)
using Glacier.Scrape.Dom;
using Glacier.Scrape.Extract;
using Glacier.Scrape.Selectors;

CompactHtmlDocument doc = CompactHtmlDocument.Parse(html);
CompiledCssSelector selector = CssSelectorEngine.Compile("div.card > span.price");
foreach (CompactHtmlNode node in selector.MatchAll(doc))
{
    Console.WriteLine(node.Text);
}

MarkdownDocumentResult md = HtmlToMarkdownConverter.ConvertWithMetadata(doc);
```

### 5. Parquet v2 & Analytical SQL (`PyArrow` + `DuckDB` -> `Glacier.Formats 2.1.0` + `Glacier.Sql 2.0.0`)

```csharp
// C# (Glacier.Formats 2.1.0 + Glacier.Sql 2.0.0 — Zstd Parquet v2 + CTEs & window functions)
using Glacier.Formats.Parquet;
using Glacier.Sql.Engine;

byte[] parquet = ParquetWriter.WriteToBytes(batch, new ParquetWriteOptions
{
    Codec = CompressionCodec.Zstd,
    PageVersion = ParquetPageVersion.V2,
    WriteBloomFilters = true
});

ExecuteResult ranked = await engine.ExecuteAsync("""
    WITH top_nodes AS (
        SELECT node, region, score, RANK() OVER (PARTITION BY region ORDER BY score DESC) AS rk
        FROM metrics
    )
    SELECT node, region, score FROM top_nodes WHERE rk = 1;
    """, context);
```

### 6. Mixed-Precision Training (`PyTorch` -> `Glacier.Tensor 2.1.0` + `Glacier.Data 2.0.0`)

```csharp
// C# (Glacier.Data 2.0.0 + Glacier.Tensor 2.1.0 — BF16 AMP, gradient accumulation & CheckpointScope)
using Glacier.Data.Training;
using Glacier.Tensor.Autograd;

using var model = new GlacierModel(net);
model.Compile(optimizer, LossKind.CrossEntropy, new TrainingOptions
{
    MixedPrecision = AmpDType.BFloat16,
    GradientAccumulationSteps = 2,
    MaxGradNorm = 1.0f,
    UseActivationCheckpointing = true
}, metrics: [GlacierMetrics.Accuracy()]);

var history = model.Fit(loader, epochs: 10);
```
