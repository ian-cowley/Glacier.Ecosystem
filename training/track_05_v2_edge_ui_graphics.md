# Track 5: v2.0.0 Edge AI, Native UI & Real-Time Graphics

![Glacier 5-Track Training Roadmap](../assets/training_roadmap.jpg)

**Estimated Time:** 5–6 hours · **Target Runtime:** `.NET 10` (`net10.0`) · **Audience:** Systems engineers shipping Native AOT edge inference, hardware-accelerated desktop/mobile apps, vector/raster codecs, and real-time simulations.

Tracks 1 through 4 cover columnar data, GraphRAG, bare-metal GPU training, and Blazor/Avalonia quality gates. Track 5 puts the **`v2.0.0` Wave 1 & Wave 2** edge stack to work: Opset 21–23 ONNX graphs (`Glacier.Onnx 2.0`), retained Flexbox/Grid desktop and mobile UIs (`Glacier.Desktop 2.0` + `Glacier.Mobile 2.0`), neural CV and tile-compute graphics (`Glacier.Vision 2.0` + `Glacier.Graphics 2.0`), and parallel ECS physics paired with Parquet v2 / AMP data loaders (`Glacier.Game 2.0` + `Glacier.Data 2.0` + `Glacier.Formats 2.0`)—all inside one Native AOT `.NET 10` binary without a browser shell or Python virtualenv tagging along.

## Prerequisites

- [.NET 10 SDK](https://dotnet.microsoft.com/download) installed ([getting started guide](../GETTING_STARTED.md))
- Working familiarity with `Span<T>`, `IDisposable`, and basic linear algebra / UI layout concepts
- Optional: [`Glacier.Notebook`](https://github.com/ian-cowley/Glacier.Notebook) (`v2.0.0`) to execute Labs 11–14 interactively

## Curriculum Map

| Module | Topic & Core Packages | Runnable Lab & Sample | Estimated Time |
| :--- | :--- | :--- | :---: |
| **[Module 1: Glacier.Onnx 2.0 Runtime & GPU Partitioning](track-05/module-01.md)** | `GraphSession`, `ExecutionWorkspace` (`0 B`), Opset 21–23 (`GroupQueryAttention`, `RotaryEmbedding`, `RMSNormalization`), `MatMulNBits`, `Glacier.Onnx.Gpu` | [`11_onnx_v2_and_vision_neural_lab.glnb`](labs/11_onnx_v2_and_vision_neural_lab.glnb) | 75 min |
| **[Module 2: Desktop 2.0 & Mobile 2.0 Native UI](track-05/module-02.md)** | `IGpuSwapchain` (D3D12/Vulkan/Metal-gated), `FlexLayoutEngine`/`GridLayoutEngine`, `OpenTypeShaper` + IME, `GestureArena`, `VirtualList`, `GlacierOnnxEdgeRunner` | [`13_desktop_mobile_v2_layouts_lab.glnb`](labs/13_desktop_mobile_v2_layouts_lab.glnb), `Glacier.Desktop.Sample`, `Glacier.Mobile.Sample` | 90 min |
| **[Module 3: Vision 2.0 Neural/GPU & Graphics 2.0 Raster/Codecs](track-05/module-03.md)** | `VisionOnnxSession`, `ObjectDetector`, `ImageEmbedder`, `VisionGpuContext`, `SvgGraphicsCanvas`, `GpuTileComputeRasterizer`, WebP/PNG/JPEG codecs | [`11_onnx_v2_and_vision_neural_lab.glnb`](labs/11_onnx_v2_and_vision_neural_lab.glnb), [`14_game_v2_ecs_physics_and_graphics_lab.glnb`](labs/14_game_v2_ecs_physics_and_graphics_lab.glnb) | 75 min |
| **[Module 4: Game 2.0 ECS/Physics & Data 2.0/Formats 2.0 Pipelines](track-05/module-04.md)** | Parallel DAG `World`/`SystemScheduler`, `DynamicBvh2D`/`XpbdSolver2D`/CCD, `GpuSpriteRenderer`, Parquet v2 Bloom pruning, `ShardedParquetDataset`, AMP/FSDP | [`12_formats_v2_and_data_loader_lab.glnb`](labs/12_formats_v2_and_data_loader_lab.glnb), [`14_game_v2_ecs_physics_and_graphics_lab.glnb`](labs/14_game_v2_ecs_physics_and_graphics_lab.glnb), `Glacier.Data.Demo`, `Glacier.Game.Sample` | 90 min |

## Architecture Across Track 5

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
    Formats["Glacier.Formats 2.0\nParquet v2 Bloom + ARROW1"] --> Data["Glacier.Data 2.0\nShardedParquet + AMP/FSDP"]
    Onnx["Glacier.Onnx 2.0\nOpset 21-23 + MatMulNBits + 0 B"] --> Vision["Glacier.Vision 2.0\nNeural CV + VisionGpuContext"]
    Onnx --> Mobile["Glacier.Mobile 2.0\nGestureArena + EdgeRunner"]
    Graphics["Glacier.Graphics 2.0\nTileCompute + SVG + WebP/PNG/JPEG"] --> Desktop["Glacier.Desktop 2.0\nIGpuSwapchain + Flex/Grid"]
    Graphics --> Game["Glacier.Game 2.0\nDAG ECS + XPBD/CCD + Sprites"]

    style Formats fill:#131419,stroke:#0891b2,color:#e5e7eb
    style Data fill:#181a20,stroke:#06b6d4,color:#e5e7eb
    style Onnx fill:#181a20,stroke:#06b6d4,color:#e5e7eb
    style Vision fill:#1e2028,stroke:#8b5cf6,color:#e5e7eb
    style Mobile fill:#1e2028,stroke:#8b5cf6,color:#e5e7eb
    style Graphics fill:#131419,stroke:#0891b2,color:#e5e7eb
    style Desktop fill:#181a20,stroke:#06b6d4,color:#e5e7eb
    style Game fill:#1e2028,stroke:#8b5cf6,color:#e5e7eb
```

## Quick Verification Commands

```powershell
dotnet run -c Release -p:NuGetAudit=false --project Glacier.Data/samples/Glacier.Data.Demo/Glacier.Data.Demo.csproj
dotnet run -c Release -p:NuGetAudit=false --project Glacier.Desktop/samples/Glacier.Desktop.Sample/Glacier.Desktop.Sample.csproj -- --headless
dotnet run -c Release -p:NuGetAudit=false --project Glacier.Mobile/samples/Glacier.Mobile.Sample/Glacier.Mobile.Sample.csproj
dotnet run -c Release -p:NuGetAudit=false --project Glacier.Game/samples/Glacier.Game.Sample/Glacier.Game.Sample.csproj -- --headless
```

After completing Track 5, open all four new labs (`11`–`14`) in [`Glacier.Notebook`](https://github.com/ian-cowley/Glacier.Notebook) or inspect the per-repo `docs/tutorials/02_v2_deep_dive.md` guides for each package.
