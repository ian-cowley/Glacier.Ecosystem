# Module 3: Zero-Alloc HTML Scraping & Classical Vision

**Track:** [Track 1: Python to Glacier](../track_01_python_to_glacier.md) · **Module:** 3 of 4 · **Estimated Time:** 60–90 minutes  
**Packages:** [`Glacier.Scrape`](https://github.com/ian-cowley/Glacier.Scrape) (`v2.0.0`), [`Glacier.Vision`](https://github.com/ian-cowley/Glacier.Vision) (`v2.0.0`)  
**Companion Lab & Workbenches:** [`labs/03_vision_and_scrape_lab.glnb`](../labs/03_vision_and_scrape_lab.glnb) · `Glacier.Scrape.App` · `Glacier.Vision.App`

---

## 1. Why This Matters

In Python, extracting structured tables from web pages and processing inspection images usually means combining BeautifulSoup or `lxml` (which allocate one Python heap object per DOM node and attribute dictionary) with OpenCV (`cv2` native C++ bindings). On high-throughput ingestion feeds or frame loops, DOM tree objects bloat the heap and OpenCV requires separate native binaries per target OS.

`Glacier.Scrape 2.0.0` pairs its `0 B` steady-state `SearchValues<T>` tokenizer (`HtmlSpanTokenizer`) and Structure-of-Arrays arena (`CompactHtmlDocument`) with readability scoring (`ContentExtractor`), RAG Markdown conversion (`HtmlToMarkdownConverter`), XXE-safe `SitemapParser`/`FeedParser`, resumable `GLSF` `PersistentCrawlFrontier` + `UrlBloomFilter`, and optional `CdpPageRenderer`. `Glacier.Vision 2.0.0` pairs with it in pure C# using `ArrayPool<T>`/`VisionArena` `ImageBuffer<T>` buffers (`0 B` steady-state `Vector512`/`Vector256`/`Vector128`), `Glacier.Vision.Gpu` (CUDA, AMD ROCm/HIP COv5, Vulkan, D3D12), `Glacier.Vision.Neural` (`Glacier.Onnx 2.0.0`), 3D camera calibration/PnP/StereoSGBM, and `Glacier.Vision.Video`.

---

## 2. Mental Model & Architecture

Both engines avoid object-per-item allocations by separating contiguous backing memory from lightweight stack views. `CompactHtmlDocument` packs node indices into parallel `int[]` arrays and attribute slices into a single `char[]` arena evaluated right-to-left by `CssSelectorEngine`. Likewise, `ImageBuffer<T>` owns 64-byte stride-aligned `ArrayPool<T>` pixel memory, while operators slice `ReadOnlyImageView<T>` and `ImageView<T>` `ref struct` handles over rows without copying pixels.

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
    Html["HTML Bytes / Chars"] --> Tok["HtmlSpanTokenizer\n(SearchValues<byte> 0 B)"]
    Tok --> Arena["CompactHtmlDocument\n(Flat SoA Arena)"]
    Arena --> Css["CssSelectorEngine & StructuredExtractor\n(Selectors, CSV, JSONL)"]
    Rgb["ImageBuffer<Rgb24>\n(ArrayPool 64B Stride)"] --> Gray["ColorConverter.Rgb24ToGray8\n(BT.601 SIMD)"]
    Gray --> Blur["ImageFilters.GaussianBlur\n(Separable 1D Passes)"]
    Blur --> Edges["EdgeDetectors.Canny / Sobel\n(ImageView<Gray8> 0 B)"]
```

---

## 3. Guided Walkthrough: BeautifulSoup + OpenCV to Glacier C#

### Step A: Python BeautifulSoup vs. `Glacier.Scrape`

In Python, querying matched elements and pulling a table takes a full Python DOM object graph:

```python
from bs4 import BeautifulSoup

soup = BeautifulSoup(html, "html.parser")
prices = [el.get_text() for el in soup.select("article.product-card[data-in-stock='true'] .price")]
```

In `Glacier.Scrape`, `CompactHtmlDocument.Parse` writes into flat SoA arrays, and `QuerySelectorAll` or `CssSelectorEngine.Compile` evaluates selectors right-to-left:

```csharp
using Glacier.Scrape.Dom;
using Glacier.Scrape.Extract;

string html = """
<article class="product-card" data-in-stock="true">
  <span class="price">$249.00</span>
</article>
<table>
  <tr><th>Sensor</th><th>Reading</th></tr>
  <tr><td>Sensor A</td><td>99.4</td></tr>
  <tr><td>Sensor B</td><td>97.8</td></tr>
</table>
""";

CompactHtmlDocument doc = CompactHtmlDocument.Parse(html);
IReadOnlyList<CompactHtmlNode> prices = doc.QuerySelectorAll("article.product-card[data-in-stock=\"true\"] .price");
Console.WriteLine($"Price: {prices[0].Text}");

IReadOnlyList<ExtractedTable> tables = StructuredExtractor.ExtractTables(doc);
Console.WriteLine(tables[0].ToCsv());
```

Run the built-in CLI (`glacier-scrape`) and desktop Inspector from the `Glacier.Scrape` repository root:

```powershell
dotnet run --project Glacier.Scrape/src/Glacier.Scrape.Cli -- select sample:ecommerce ".product-card .price" --json
dotnet run --project Glacier.Scrape/src/Glacier.Scrape.Cli -- bench --iterations 5000 --size-kb 32
```

On the reference Ryzen AI 9 HX 370 workstation (`v2.0.0` Release), `HtmlSpanTokenizer` scans `32.1 KB` UTF-8 documents at `76.59 us/doc` (`408.9 MB/s`) with `0 B` total steady-state allocation across `5,000` documents, while `ConvertToMarkdown` converts readability-extracted pages in `13.324 us` and `UrlBloomFilterContains` runs in `63.47 ns` (`0 B`).

### Step B: Python OpenCV vs. `Glacier.Vision`

In Python OpenCV, each filter call allocates a fresh `numpy.ndarray`:

```python
import cv2

gray = cv2.cvtColor(rgb, cv2.COLOR_RGB2GRAY)
blurred = cv2.GaussianBlur(gray, (0, 0), sigmaX=1.4)
edges = cv2.Canny(blurred, 45, 130)
```

In `Glacier.Vision`, you allocate reusable `ImageBuffer<T>` owners once up front (`using var`) and pass `.AsReadOnlyView()` and `.AsView()` into stateless SIMD operators:

```csharp
using Glacier.Vision.Color;
using Glacier.Vision.Core;
using Glacier.Vision.Edges;
using Glacier.Vision.Filters;
using Glacier.Vision.Io;

using var rgb = ProceduralPatterns.CreateSyntheticScene(640, 480);
using var gray = ImageBuffer.CreateGray8(640, 480);
using var blurred = ImageBuffer.CreateGray8(640, 480);
using var edges = ImageBuffer.CreateGray8(640, 480);

ColorConverter.Rgb24ToGray8(rgb.AsReadOnlyView(), gray.AsView());
ImageFilters.GaussianBlur(gray.AsReadOnlyView(), blurred.AsView(), sigma: 1.4f);
EdgeDetectors.Canny(blurred.AsReadOnlyView(), edges.AsView(), lowThreshold: 45f, highThreshold: 130f);

byte[] pngBytes = ImageCodecBridge.EncodePng(edges.AsReadOnlyView());
byte[] webpBytes = ImageCodecBridge.EncodeWebP(edges.AsReadOnlyView());
Console.WriteLine($"Canny PNG={pngBytes.Length} B, WebP={webpBytes.Length} B ({edges.Width}x{edges.Height})");
```

Launch the interactive desktop workbenches (`Glacier Scrape Inspector` `2.0.0` with Readability/Markdown & Sitemap/Feed tabs, and `Glacier Vision Studio` `2.0.0` with 4K `<canvas>` rendering, GPU backend selector, optical flow, depth, and live video) to tune selectors and filter thresholds visually:

```powershell
dotnet run --project Glacier.Scrape/src/Glacier.Scrape.App -c Release
dotnet run --project Glacier.Vision/src/Glacier.Vision.App/Glacier.Vision.App.csproj -c Release
```

---

## 4. Common Pitfalls & Debugging

1. **Expecting `CompactHtmlDocument` alone to execute client-side JavaScript:** `CompactHtmlDocument` parses static and server-rendered HTML plus JSON-LD blocks (`StructuredExtractor`). For JS-hydrated SPAs, configure the optional `CdpPageRenderer` (`IPageRenderer`) in `Glacier.Scrape 2.0.0`.
2. **Passing CSS pseudo-elements like `::before` or `::after`:** `CssSelectorEngine` rejects styling pseudo-elements because a static HTML DOM holds no layout box tree. Stick to tag, class, ID, attribute, combinator, `:nth-child`, and `:not(...)` selectors.
3. **Forgetting `using` on `ImageBuffer<T>` or `VisionArena`:** Every `ImageBuffer<T>` rents its 64-byte aligned array from `ArrayPool<T>.Shared`. Dropping a buffer without `Dispose()` forces `ArrayPool` to allocate fresh arrays under load.
4. **Re-allocating destination `ImageBuffer<Gray8>` per video frame:** Allocate `gray`, `blurred`, and `edges` once outside your frame loop and pass `.AsView()` repeatedly so `Rgb24ToGray8` (`0.106 ms` at VGA, `0.678 ms` at 1080p), `GaussianBlur` (`0.396 ms` at VGA), and `Canny` (`0.790 ms` at VGA) hit `0 B/op` steady-state allocation—or move the pipeline into device VRAM with `VisionGpuContext` (`0.044 ms` CUDA / `0.167 ms` AMD HIP / `0.090 ms` Vulkan / `0.321 ms` D3D12 for `1080p` `Rgb24ToGray8`).

---

## 5. Hands-On Exercise

Parse an HTML catalog snippet containing three `<tr data-active="true|false">` rows of image dimensions (`Name`, `Width`, `Height`), select only active rows via `CssSelectorEngine.Compile`, then build a `320x240` procedural checkerboard with `ProceduralPatterns.CreateCheckerboard`, threshold it with `Thresholding.Otsu`, and apply `MorphologyOps.Open` before measuring steady-state allocations on `ColorConverter.Rgb24ToGray8`.

<details>
<summary>Worked Solution</summary>

```csharp
using Glacier.Scrape.Dom;
using Glacier.Scrape.Selectors;
using Glacier.Vision.Color;
using Glacier.Vision.Core;
using Glacier.Vision.Io;
using Glacier.Vision.Morphology;
using Glacier.Vision.Threshold;

string html = """
<table>
  <tr data-active="true"><td>Cam-1</td><td>320</td><td>240</td></tr>
  <tr data-active="false"><td>Cam-2</td><td>640</td><td>480</td></tr>
  <tr data-active="true"><td>Cam-3</td><td>320</td><td>240</td></tr>
</table>
""";

CompactHtmlDocument doc = CompactHtmlDocument.Parse(html);
CompiledCssSelector activeSel = CssSelectorEngine.Compile("tr[data-active=\"true\"] > td:first-child");
foreach (CompactHtmlNode cell in activeSel.MatchAll(doc))
{
    Console.WriteLine($"Active camera: {cell.Text}");
}

using var rgb = ProceduralPatterns.CreateCheckerboard(320, 240, tileSize: 32);
using var gray = ImageBuffer.CreateGray8(320, 240);
using var mask = ImageBuffer.CreateGray8(320, 240);
using var opened = ImageBuffer.CreateGray8(320, 240);

// Warm up SIMD path
ColorConverter.Rgb24ToGray8(rgb.AsReadOnlyView(), gray.AsView());

long b0 = GC.GetAllocatedBytesForCurrentThread();
ColorConverter.Rgb24ToGray8(rgb.AsReadOnlyView(), gray.AsView());
long alloc = GC.GetAllocatedBytesForCurrentThread() - b0;

Thresholding.Otsu(gray.AsReadOnlyView(), mask.AsView());
MorphologyOps.Open(mask.AsReadOnlyView(), opened.AsView(), radius: 1, shape: MorphShape.Box);
Console.WriteLine($"Rgb24ToGray8 steady-state alloc={alloc} B, opened={opened.Width}x{opened.Height}");
```

</details>

---

## 6. Self-Check

1. Why does `CompactHtmlDocument` use parallel `int[]` arrays and a single `char[]` arena instead of one C# object per HTML element?
<details>
<summary>Answer</summary>
Object-per-node trees incur per-object GC headers, pointer chasing, and per-node `Dictionary<string, string>` allocations. A Structure-of-Arrays (SoA) arena packs elements into contiguous integer indices and attribute slices so parsing and right-to-left CSS matching stay cache-local.
</details>

2. Why are `ImageView<T>` and `ReadOnlyImageView<T>` declared as `ref struct` types instead of classes?
<details>
<summary>Answer</summary>
`ref struct` views hold `Span<T>` slices directly on the stack with zero heap allocation, enabling zero-copy `Slice(x, y, w, h)` ROI views while keeping `ImageBuffer<T>` solely responsible for `ArrayPool<T>` ownership and `IDisposable` cleanup.
</details>

3. What role does `ImageCodecBridge` play alongside built-in `Glacier.Vision` BMP/PPM/JPEG/WebP codecs?
<details>
<summary>Answer</summary>
`Glacier.Vision 2.0.0` handles BMP, PPM, PGM, baseline JPEG, and lossless WebP directly (`ImageCodecBridge.EncodeWebP`, `DecodeJpeg`), and bridges full RFC 2083 PNG encoding/decoding to `Glacier.Graphics 2.0.0` via `ImageCodecBridge`.
</details>

---

**Navigation:** [Previous: Module 2 — Signal Processing, FFT & Statistics](module-02.md) · [Track 1 Overview](../track_01_python_to_glacier.md) · [Next: Module 4 — Time-Series, Tabular ML & Interactive Notebooks](module-04.md)
