# Use Case 03: Classical Computer Vision & ML Inspection

**Packages:** `Glacier.Vision`, `Glacier.Graphics`, `Glacier.ML`, `Glacier.Onnx`, `Glacier.Tensor`

## Problem Solved

Industrial inspection and visual automation often deploy multi-hundred-megabyte OpenCV + PyTorch Docker images just to preprocess images, extract contours/keypoints, and score a classifier. Glacier executes both classical CV and ML inference inside one Native AOT executable.

## Pipeline Architecture

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'darkMode': true }}}%%
flowchart LR
    Img["Image Codec\nGlacier.Graphics / Vision"] -->|"Pooled ImageBuffer"| Prep["CLAHE & Gaussian\nGlacier.Vision"]
    Prep -->|"Otsu & Morphology"| Feat["Contours, FAST-9 & ORB\nGlacier.Vision"]
    Feat -->|"Feature Vectors"| Tab["GBDT / K-Means\nGlacier.ML"]
    Prep -->|"Tensor Span"| Net["INT8 / Autograd\nGlacier.Onnx / Tensor"]

    style Img fill:#238636,stroke:#3fb950,color:#ffffff
    style Prep fill:#1f6feb,stroke:#58a6ff,color:#ffffff
    style Feat fill:#1f6feb,stroke:#58a6ff,color:#ffffff
    style Tab fill:#8957e5,stroke:#bc8cff,color:#ffffff
    style Net fill:#8957e5,stroke:#bc8cff,color:#ffffff
```

## Integration Steps

1. Decode PNG/JPEG/BMP frames into pooled `ImageBuffer<Rgb24>` memory (`Glacier.Vision` + `Glacier.Graphics`).
2. Tune parameters interactively in `Glacier Vision Studio` with the live split before/after slider and overlay inspector.
3. Extract connected-component geometry (area, perimeter, bounding box) and pass tabular descriptors into `Glacier.ML` (`FastGradientBoostedClassifier`) or `Glacier.Onnx`.
4. Reuse pre-allocated scratch buffers across frames for steady-state `0 B` heap allocation.
