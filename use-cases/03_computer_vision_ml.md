# Use Case 03: Classical Computer Vision & ML Inspection

![Classical Computer Vision & ML Pipeline](assets/uc03_vision_ml.jpg)

**Packages:** [`Glacier.Vision`](https://github.com/ian-cowley/Glacier.Vision), [`Glacier.Graphics`](https://github.com/ian-cowley/Glacier.Graphics), [`Glacier.ML`](https://github.com/ian-cowley/Glacier.ML), [`Glacier.Onnx`](https://github.com/ian-cowley/Glacier.Onnx), [`Glacier.Tensor`](https://github.com/ian-cowley/Glacier.Tensor)

## Problem Solved

Industrial inspection and visual automation often deploy multi-hundred-megabyte OpenCV and PyTorch Docker images just to preprocess frames, extract contours or keypoints, and score a classifier. Glacier executes both classical CV and ML inference inside one Native AOT executable.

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
    Img["Image Codec\nGlacier.Graphics / Vision"] -->|"Pooled ImageBuffer"| Prep["CLAHE & Gaussian\nGlacier.Vision"]
    Prep -->|"Otsu & Morphology"| Feat["Contours, FAST-9 & ORB\nGlacier.Vision"]
    Feat -->|"Feature Vectors"| Tab["GBDT / K-Means\nGlacier.ML"]
    Prep -->|"Tensor Span"| Net["INT8 / Autograd\nGlacier.Onnx / Tensor"]

    style Img fill:#181a20,stroke:#f59e0b,color:#e5e7eb
    style Prep fill:#181a20,stroke:#06b6d4,color:#e5e7eb
    style Feat fill:#181a20,stroke:#06b6d4,color:#e5e7eb
    style Tab fill:#181a20,stroke:#06b6d4,color:#e5e7eb
    style Net fill:#181a20,stroke:#8b5cf6,color:#e5e7eb
```

## Integration Steps

1. Decode PNG, JPEG, or BMP frames into pooled `ImageBuffer<Rgb24>` memory (`Glacier.Vision` + `Glacier.Graphics`).
2. Tune thresholds interactively in `Glacier Vision Studio` with the live split before/after slider and overlay inspector.
3. Extract connected-component geometry (area, perimeter, bounding box) and pass tabular descriptors into `Glacier.ML` or `Glacier.Onnx`.
4. Reuse pre-allocated scratch buffers across frames for steady-state `0 B` heap allocation.

Hands-on practice starts in [Lab 03: Scraping & Classical Vision](../training/labs/03_vision_and_scrape_lab.glnb).
