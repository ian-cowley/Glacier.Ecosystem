# Use Case 03: Classical, GPU & Neural Computer Vision + ML Inspection

![Classical Computer Vision & ML Pipeline](assets/uc03_vision_ml.jpg)

**Packages:** [`Glacier.Vision`](https://github.com/ian-cowley/Glacier.Vision) (`2.0.0`), [`Glacier.Graphics`](https://github.com/ian-cowley/Glacier.Graphics) (`2.0.0`), [`Glacier.ML`](https://github.com/ian-cowley/Glacier.ML) (`2.0.0`), [`Glacier.Onnx`](https://github.com/ian-cowley/Glacier.Onnx) (`2.0.0`), [`Glacier.Tensor`](https://github.com/ian-cowley/Glacier.Tensor) (`2.0.0`), [`Glacier.Data`](https://github.com/ian-cowley/Glacier.Data) (`2.0.0`)

## Problem Solved

Industrial inspection and visual automation often deploy multi-hundred-megabyte OpenCV and PyTorch Docker images just to preprocess frames, extract contours or keypoints, and score a classifier. Glacier executes classical CV, GPU preprocessing, ONNX vision detection, tabular ML with `TreeShapExplainer`, and AMP autograd inside one Native AOT executable.

## Pipeline Architecture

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
    Img["PNG / JPEG / WebP / Video\nGlacier.Graphics 2.0 / Vision.Video"] -->|"ImageBuffer / GpuImageBuffer"| Prep["SIMD & Multi-GPU Prep\nGlacier.Vision 2.0 & Vision.Gpu"]
    Prep -->|"Otsu, PnP, SGBM, Flow"| Feat["Contours, ORB & Stereo\nGlacier.Vision 2.0"]
    Feat -->|"Tabular Features"| Tab["GBDT (GOSS/EFB) + TreeSHAP\nGlacier.ML 2.0"]
    Prep -->|"Zero-Copy Tensor / Workspace"| Net["Opset 21-23 & FlashAttention\nGlacier.Onnx 2.0 / Tensor 2.0 / Data 2.0"]

    style Img fill:#181a20,stroke:#f59e0b,color:#e5e7eb
    style Prep fill:#181a20,stroke:#06b6d4,color:#e5e7eb
    style Feat fill:#181a20,stroke:#06b6d4,color:#e5e7eb
    style Tab fill:#181a20,stroke:#06b6d4,color:#e5e7eb
    style Net fill:#181a20,stroke:#8b5cf6,color:#e5e7eb
```

## Integration Steps

1. Decode PNG, JPEG, lossless WebP, or video frames (`Glacier.Vision.Video`) into pooled `ImageBuffer<Rgb24>` or VRAM `GpuImageBuffer<T>` memory (`Glacier.Vision 2.0.0` + `Glacier.Graphics 2.0.0`).
2. Run CPU SIMD operators (`0 B/op`) or device-resident CUDA, AMD ROCm/HIP COv5, Vulkan, and Direct3D 12 kernels via `VisionGpuContext`, and tune 4K pipelines live inside `Glacier Vision Studio`.
3. Extract connected-component geometry, ORB keypoints, or 3D stereo depth (`StereoSGBM`/`SolvePnPRansac`) into `Glacier.ML 2.0.0` (`FastGradientBoostedClassifier` + `0.0 B/op` `TreeShapExplainer`), or run `Glacier.Vision.Neural` (`YOLO`, `SAM2`, `Depth Anything V2`, `PaddleOCR`) over `Glacier.Onnx 2.0.0` (`ExecutionWorkspace` + `Glacier.Onnx.Gpu`).
4. Train or fine-tune custom vision backbones with `Glacier.Tensor 2.0.0` (`FlashAttentionKernels`, `Half`/`BFloat16`, `CheckpointScope`) and `Glacier.Data 2.0.0` (`WebDataset` tar shards, `GlacierModel` `AMP`/`GradScaler`).

Hands-on practice starts in [Lab 03: Scraping & Classical Vision](../training/labs/03_vision_and_scrape_lab.glnb).
