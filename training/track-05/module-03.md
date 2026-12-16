[Training Hub](../README.md) / [Track 5: v2.0.0 Edge AI, Native UI & Graphics](../track_05_v2_edge_ui_graphics.md) / **Module 3**

# Module 3: `Glacier.Vision 2.0` & `Glacier.Graphics 2.0` — Neural/GPU CV, Tile Compute & Image Codecs

**Estimated Time:** 75 minutes | **Packages:** [`Glacier.Vision`](https://github.com/ian-cowley/Glacier.Vision) (`v2.0.0`, `Vision.Gpu`, `Vision.Neural`), [`Glacier.Graphics`](https://github.com/ian-cowley/Glacier.Graphics) (`v2.0.0`) | **Companion Labs:** [`11_onnx_v2_and_vision_neural_lab.glnb`](../labs/11_onnx_v2_and_vision_neural_lab.glnb) · [`14_game_v2_ecs_physics_and_graphics_lab.glnb`](../labs/14_game_v2_ecs_physics_and_graphics_lab.glnb)

---

## 1. Why This Matters

Computer vision and 2D vector rendering usually force teams to bolt together OpenCV, Skia, libpng, libjpeg-turbo, libwebp, and ONNX Runtime C++ binaries—then spend half their release cycle chasing `DllNotFoundException` across `runtimes/` folders instead of tuning actual pipelines. `Glacier.Vision 2.0.0` and `Glacier.Graphics 2.0.0` replace those native dependencies with pure `.NET 10` SIMD, multi-vendor GPU shaders, and zero-dependency codecs.

In `Glacier.Vision 2.0.0`, `VisionGpuContext` accelerates preprocessing and filters across CUDA, AMD ROCm/HIP COv5, Vulkan, and D3D12, while `Glacier.Vision.Neural` (`VisionOnnxSession`, `ObjectDetector`, `InstanceSegmenter`, `ImageEmbedder`, `MonocularDepthEstimator`, `RaftFlowEstimator`, `PaddleOcrPipeline`) feeds frames directly into `Glacier.Onnx 2.0.0`. Beneath it, `Glacier.Graphics 2.0.0` renders curves through `SvgGraphicsCanvas` or 16×16 analytical `TileComputeRasterizer` / `GpuTileComputeRasterizer` (`SPIR-V` / `WGSL`), shapes glyphs with `OpenTypeShaper`, and encodes RFC 2083 PNG, baseline JPEG, lossless VP8L WebP, and PDF 1.7 in managed code.

---

## 2. Mental Model & Architecture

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
    Img["ImageBuffer&lt;Rgb24&gt;\n(VisionArena 0 B Scratch)"] -->|"CPU SIMD or VisionGpuContext"| Pre["Fused NCHW Preprocess\nResize + Normalize + SwapRB"]
    Pre --> Neural["Glacier.Vision.Neural\nVisionOnnxSession -> ObjectDetector / ImageEmbedder"]
    Path["VectorPath + OpenTypeShaper"] -->|"IGraphicsCanvas"| Svg["SvgGraphicsCanvas\n(Resolution-Independent SVG)"]
    Path -->|"VectorCommandBuffer"| Tile["TileComputeRasterizer / CpuTileComputeBackend\n(16x16 Analytical Coverage -> LinearFramebuffer)"]
    Tile --> Codec["PngEncoder / JpegEncoder / WebpEncoder (VP8L)"]
```

- **Shared `VisionOnnxSession` Workspace:** `ObjectDetector` (YOLO / RT-DETR with letterboxing and class-aware NMS) and `ImageEmbedder` (DINOv2 / CLIP with `NormalizeL2` + SIMD `CosineSimilarity`) reuse `VisionOnnxSession`'s internal NCHW buffer and `ExecutionWorkspace`—or run preprocessing straight on VRAM via `GpuVisionOps.FusedPreprocessToTensor`.
- **Dual Vector + Tile-Compute Graphics:** One `VectorPath` draws onto `SvgGraphicsCanvas` for scalable vector output (including `Glacier.Plot 2.0.0` notebooks) or `TileComputeRasterizer` / `GpuTileComputeRasterizer` onto a `LinearFramebuffer`, then serializes cleanly via `PngEncoder`, `JpegEncoder`, or lossless `WebpEncoder`.

---

## 3. Guided Walkthrough

### Step A: Neural Embedding Extraction With `VisionOnnxSession` & `ImageEmbedder`

In [Lab 11](../labs/11_onnx_v2_and_vision_neural_lab.glnb), an in-memory `GlobalAveragePool -> Flatten` graph runs over synthetic `ProceduralPatterns` RGB frames through `VisionOnnxSession.Compile`:

```csharp
using Glacier.Onnx.Ir;
using Glacier.Vision.Core;
using Glacier.Vision.Io;
using Glacier.Vision.Neural;

using var img = ProceduralPatterns.CreateGeometricShapes(32, 32);
using var g = new GlacierGraph { Name = "gap_emb" };
g.Inputs.Add(new GlacierValueInfo { Name = "img", DataType = GlacierDataType.Float32, Shape = [1, 3, 32, 32] });
g.Outputs.Add(new GlacierValueInfo { Name = "emb", DataType = GlacierDataType.Float32, Shape = [1, 3] });
var gap = new GlacierNode { Name = "gap", OpType = GlacierOpType.GlobalAveragePool };
gap.Inputs.Add("img"); gap.Outputs.Add("p");
var flat = new GlacierNode { Name = "flat", OpType = GlacierOpType.Flatten };
flat.Inputs.Add("p"); flat.Outputs.Add("emb");
flat.Attributes["axis"] = GlacierAttribute.Int(1);
g.Nodes.AddRange([gap, flat]);

using var session = VisionOnnxSession.Compile(g, VisionInferenceDevice.Cpu);
using var embedder = new ImageEmbedder(session, inputWidth: 32, inputHeight: 32);
float[] emb = embedder.ComputeEmbedding(img.AsReadOnlyView(), l2Normalize: true);
Console.WriteLine($"Self-cosine={ImageEmbedder.CosineSimilarity(emb, emb):F4}");
```

### Step B: SVG, `TileComputeRasterizer` & Lossless VP8L WebP in `Glacier.Graphics 2.0.0`

Notice how one `VectorPath` renders identically to SVG text and a 16×16 analytical `LinearFramebuffer`, then survives a lossless `WebpEncoder.EncodeLossless` / `WebpDecoder.Decode` round-trip with zero changed pixels:

```csharp
using Glacier.Graphics;
using Glacier.Graphics.Codecs.Webp;
using Glacier.Graphics.Raster;
using Glacier.Graphics.Svg;
using Glacier.Graphics.Vector;

var path = new VectorPath();
path.MoveTo(64f, 12f); path.LineTo(112f, 112f); path.LineTo(16f, 112f); path.Close();
var paint = new Paint(new Rgba32(6, 182, 212, 255), PaintStyle.Fill);

using var svg = new SvgGraphicsCanvas(128, 128);
svg.Clear(new Rgba32(15, 16, 20, 255));
svg.DrawPath(in path, in paint);
string svgXml = svg.ToSvgString();

using var fb = new LinearFramebuffer(128, 128);
new CpuGraphicsCanvas(fb).Clear(new Rgba32(15, 16, 20, 255));
new TileComputeRasterizer().Rasterize(fb, path, paint.Color);

byte[] webp = WebpEncoder.EncodeLossless(fb);
using var decoded = WebpDecoder.Decode(webp);
Console.WriteLine($"SVG={svgXml.Length} chars, WebP={webp.Length} B, Decoded={decoded.Width}x{decoded.Height}");
```

Run the CPU-safe tests for both libraries:

```powershell
dotnet test Glacier.Vision/Glacier.Vision.slnx -c Release -p:NuGetAudit=false --filter "Hardware!=Gpu"
dotnet test Glacier.Graphics/Glacier.Graphics.slnx -c Release -p:NuGetAudit=false --filter "Hardware!=Gpu"
```

---

## 4. Common Pitfalls & Debugging

1. **Escaping `outputs` spans outside `VisionOnnxSession.RunImage`:** `outputs` point into reused `ExecutionWorkspace` slots that are overwritten on the next frame. Copy embeddings or detections inside the callback before returning.
2. **Assuming `CpuTileComputeBackend.IsHardwareAccelerated` is `true`:** Pure-CPU backends report `IsHardwareAccelerated == false` honestly so callers know when a compute shader fell back to CPU `Parallel.For`.
3. **Comparing `JpegEncoder` output byte-for-byte like `WebpEncoder.EncodeLossless`:** Baseline JPEG (`JpegSubsampling.YCbCr420`) is lossy DCT compression—check PSNR or bounded channel error instead of pixel equality, and use `PngEncoder` or `WebpEncoder.EncodeLossless` when exact pixel identity is required.
4. **Calling `VisionGpuContext.Create(VisionGpuBackend.Metal)` on non-Apple hosts:** Explicit GPU backend requests throw `PlatformNotSupportedException` when the driver is absent rather than quietly executing on CPU.

---

## 5. Hands-On Exercise

Extend Step B to also encode `fb` with `JpegEncoder.Encode(fb, new JpegEncodeOptions(Quality: 92, Subsampling: JpegSubsampling.YCbCr444))` (using `Glacier.Graphics.Codecs.Jpeg`), decode it back with `JpegDecoder.Decode`, and compute the Peak Signal-to-Noise Ratio (`PSNR`) against `fb` alongside the lossless WebP size.

<details>
<summary>Worked Solution</summary>

```csharp
using System;
using Glacier.Graphics;
using Glacier.Graphics.Codecs.Jpeg;
using Glacier.Graphics.Codecs.Webp;
using Glacier.Graphics.Raster;
using Glacier.Graphics.Vector;

var tri = new VectorPath();
tri.MoveTo(64f, 12f); tri.LineTo(112f, 112f); tri.LineTo(16f, 112f); tri.Close();

using var fb = new LinearFramebuffer(128, 128);
new CpuGraphicsCanvas(fb).Clear(new Rgba32(15, 16, 20, 255));
new TileComputeRasterizer().Rasterize(fb, tri, new Rgba32(6, 182, 212, 255));

byte[] webpBytes = WebpEncoder.EncodeLossless(fb);
byte[] jpegBytes = JpegEncoder.Encode(fb, new JpegEncodeOptions(Quality: 92, Subsampling: JpegSubsampling.YCbCr444));
using var jpegDecoded = JpegDecoder.Decode(jpegBytes);

var orig = fb.AsRgbaSpan();
var dec = jpegDecoded.AsRgbaSpan();
double mse = 0.0;
for (int i = 0; i < orig.Length; i++)
{
    double dr = orig[i].R - dec[i].R;
    double dg = orig[i].G - dec[i].G;
    double db = orig[i].B - dec[i].B;
    mse += (dr * dr + dg * dg + db * db) / 3.0;
}
mse /= orig.Length;
double psnr = mse <= 1e-9 ? 99.0 : 10.0 * Math.Log10((255.0 * 255.0) / mse);
Console.WriteLine($"WebP={webpBytes.Length} B (lossless), JPEG={jpegBytes.Length} B (PSNR={psnr:F2} dB)");
```

</details>

---

## 6. Self-Check

1. **Why does `ObjectDetector` pad images with neutral gray (`114`) instead of stretching aspect ratios directly?**
   <details>
   <summary>Answer</summary>
   Aspect-preserving letterboxing prevents geometric distortion of bounding boxes and scales coordinates cleanly back into source image pixel coordinates via `scale`, `padX`, and `padY`.
   </details>

2. **How do `TileComputeRasterizer` and `CpuTileComputeBackend` evaluate interior vs. boundary tiles?**
   <details>
   <summary>Answer</summary>
   Stage 1 bins path segments into 16×16 tiles, Stage 2 classifies each tile as `Empty`, `Full` (solid shade with zero segment math), or `Complex`, and Stage 3 computes exact trapezoidal coverage only on `Complex` tiles.
   </details>

3. **When should you pick `WebpEncoder.EncodeLossless` over `JpegEncoder.Encode`?**
   <details>
   <summary>Answer</summary>
   Use lossless VP8L WebP (or PNG) for crisp UI chrome, plots, and golden pixel-exact regression artifacts; use JPEG for natural photography where bounded lossy compression beats file size.
   </details>

---

[Previous: Module 2 — Desktop 2.0 & Mobile 2.0 Native UI](module-02.md) · [Track 5 Overview](../track_05_v2_edge_ui_graphics.md) · [Next: Module 4 — Game 2.0 ECS/Physics & Data 2.0/Formats 2.0](module-04.md)
