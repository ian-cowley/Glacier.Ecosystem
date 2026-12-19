[Training Hub](../README.md) / [Track 5: v2.0.0 Edge AI, Native UI & Graphics](../track_05_v2_edge_ui_graphics.md) / **Module 2**

# Module 2: `Glacier.Desktop 2.0` & `Glacier.Mobile 2.0` — Native Swapchains, Layouts & Edge AI

**Estimated Time:** 90 minutes | **Packages:** [`Glacier.Desktop`](https://github.com/ian-cowley/Glacier.Desktop) (`v2.0.0`), [`Glacier.Mobile`](https://github.com/ian-cowley/Glacier.Mobile) (`v2.0.0`) | **Companion Lab:** [`13_desktop_mobile_v2_layouts_lab.glnb`](../labs/13_desktop_mobile_v2_layouts_lab.glnb)

---

## 1. Why This Matters

Shipping a 150 MB browser binary just to render a toolbar, a data grid, and a button is an impressive way to make a 20-line telemetry tool feel heavy. `Glacier.Desktop 2.0.0` and `Glacier.Mobile 2.0.0` build native retained visual trees directly on `.NET 10` (`<IsAotCompatible>true</IsAotCompatible>`, `0` trim/AOT warnings), producing `3.14 MB` Native AOT executables that launch in milliseconds.

Both engines share clean architectural invariants: Taffy-grade Flexbox/Grid layout solvers (`FlexLayoutEngine`, `GridLayoutEngine`) with `0 B` `LayoutCache` hits, hardware-accelerated swapchains (`D3D12Swapchain` DirectComposition `Present1`, `VulkanSwapchain`, `VulkanMobileSwapchain`, hardware-gated `MetalSwapchain`/`MetalMobileSwapchain`), OpenType shaping + IME input, lock-free touch disambiguation (`TouchRingBuffer` + `GestureArena`), `SemanticsTree` accessibility nodes, and direct `GlacierOnnxEdgeRunner` (`Glacier.Onnx 2.0.0`) inference.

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
flowchart TB
    Desk["Glacier.Desktop 2.0\nGridPanel + FlexRow + VirtualDataGrid"] --> DeskLayout["FlexLayoutEngine / GridLayoutEngine\n(0 B LayoutCache + PerMonitorV2 DPI)"]
    DeskLayout --> DeskSwap["IGpuSwapchain\nD3D12 Present1 | Vulkan | Metal (gated) | Headless"]
    Mob["Glacier.Mobile 2.0\nSafeAreaView + VirtualList + TextInput"] --> Touch["TouchRingBuffer (32B SPSC)\n-> GestureArena (Tap vs Pan)"]
    Touch --> MobSwap["IMobileSwapchain\nVulkanMobileSwapchain | Metal (gated) | HeadlessCompositor"]
    Mob --> Edge["GlacierOnnxEdgeRunner\n(Glacier.Onnx 2.0 0 B Steady State)"]
```

- **Retained Desktop Rendering (`Glacier.Desktop 2.0.0`):** `SwapchainFactory.Create` picks Direct3D 12 (`scRGB FP16` / `HDR10` + DirectComposition dirty `Present1` at `0.162 ms/frame`) or Vulkan (`VulkanSwapchain`) on live windows, or `HeadlessWindowRenderer` in CI—while `VirtualDataGrid` binds `1M` `Glacier.Polaris` rows without per-row object cloning.
- **120 Hz Mobile & Edge Runtime (`Glacier.Mobile 2.0.0`):** `TouchRingBuffer` passes `32 B` `TouchSnapshot` structs lock-free to `GestureArena`, `SafeAreaView` honors status bar, notch, and software keyboard (`IME`) insets, `SemanticsTree` exports TalkBack/VoiceOver bounds, and `GlacierOnnxEdgeRunner` runs compiled ONNX/TFLite models on-device at `0 B` steady state.

---

## 3. Guided Walkthrough

### Step A: Desktop `GridPanel` + `FlexRow` + `HeadlessWindowRenderer`

Notice how `GridPanel` mixes fixed `GridTrack.Px(180f)` sidebars with `GridTrack.Fr(1f)` fluid panes while `HeadlessWindowRenderer` renders the exact `CpuGraphicsCanvas` pixel output deterministically for regression suites:

```csharp
using Glacier.Desktop.Grids;
using Glacier.Desktop.Interop;
using Glacier.Desktop.Layout;
using Glacier.Desktop.UI;
using Glacier.Desktop.UI.Containers;
using Glacier.Desktop.UI.Controls;
using Glacier.Desktop.Windowing;

var df = PolarisGridBridge.CreateSyntheticBenchmarkFrame(50_000);
var sidebar = new TextBlock("Workspace") { Margin = new Thickness(8f) };
var header = new FlexRow(spacing: 12f) { Height = 36f };
header.LayoutStyle.JustifyContent = JustifyContent.SpaceBetween;
header.Add(new TextBlock("Metrics"));
header.Add(new DesktopButton("Refresh"));

var content = new FlexColumn(spacing: 8f);
content.Add(header);
content.Add(new VirtualDataGrid { SourceDataFrame = df });

var root = new GridPanel(columnGap: 12f, rowGap: 8f)
{
    Columns = [GridTrack.Px(180f), GridTrack.Fr(1f)],
    Rows = [GridTrack.Fr(1f)]
};
root.Add(sidebar, row: 0, column: 0);
root.Add(content, row: 0, column: 1);

using var renderer = new HeadlessWindowRenderer(800, 600);
renderer.BeginFrame();
renderer.RenderTree(root, 800f, 600f);
renderer.EndFrame();
```

### Step B: Mobile `GestureArena`, `SafeAreaView` & `GlacierOnnxEdgeRunner`

When a user starts dragging down a `VirtualList`, `PanGestureRecognizer` crosses its `8dp` `TouchSlop` and calls `arena.TryClaim(pointerId, pan)`, calling `Reset()` on `TapGestureRecognizer` so the row never fires a phantom click at the end of a scroll:

```csharp
using System.Diagnostics;
using Glacier.Mobile.Edge;
using Glacier.Mobile.Input;
using Glacier.Mobile.Rendering;
using Glacier.Mobile.UI.Layouts;
using Glacier.Onnx.Ir;

var tap = new TapGestureRecognizer();
var pan = new PanGestureRecognizer { TouchSlop = 8f };
var arena = new GestureArena();
arena.AddCompetitor(1, tap);
arena.AddCompetitor(1, pan);

long t0 = Stopwatch.GetTimestamp();
var down = new TouchEvent(t0, 1, 100f, 200f, TouchPhase.Began);
tap.ProcessTouch(in down); pan.ProcessTouch(in down);

var move = new TouchEvent(t0 + 1000, 1, 100f, 230f, TouchPhase.Moved);
pan.ProcessTouch(in move); tap.ProcessTouch(in move);
if (pan.State == GestureState.Began) arena.TryClaim(1, pan);

// SafeAreaView applies notch + status bar insets via DisplayMetrics.DefaultPhoneSafeArea
var safeArea = new SafeAreaView { Content = new VirtualList() };
safeArea.ApplyDisplayMetrics(DisplayMetrics.DefaultPhoneSafeArea);
safeArea.Measure(393f, 852f);
safeArea.Arrange(0f, 0f, 393f, 852f);
```

Run both sample benchmarks headlessly:

```powershell
dotnet run -c Release -p:NuGetAudit=false --project Glacier.Desktop/samples/Glacier.Desktop.Sample/Glacier.Desktop.Sample.csproj -- --headless
dotnet run -c Release -p:NuGetAudit=false --project Glacier.Mobile/samples/Glacier.Mobile.Sample/Glacier.Mobile.Sample.csproj
```

---

## 4. Common Pitfalls & Debugging

1. **Testing `SafeAreaView` with `DisplayMetrics.DefaultPhone` expecting non-zero insets:** `DisplayMetrics.DefaultPhone` sets `SafeAreaInsets = Thickness.Zero` for flat screens. Use `DisplayMetrics.DefaultPhoneSafeArea` (`Top = 59f, Bottom = 34f`) or `DefaultTablet` when verifying cutout/IME clearance.
2. **Checking `SwapchainFactory.Create(window, desc, SwapchainBackend.Direct3D12)` on Linux:** Explicit GPU swapchain enums never silently fall back to `SoftwareSwapchain`—requesting D3D12 on Linux or Metal on Windows throws `PlatformNotSupportedException`. Use `SwapchainBackend.Auto` for cross-platform defaults and inspect `SwapchainFactory.LastFallbackReason`.
3. **Feeding `TapGestureRecognizer` and `PanGestureRecognizer` without a shared `GestureArena`:** Without `arena.TryClaim(pointerId, pan)`, fast short drags can satisfy both recognizers or leave stale tap state on pointer reuse.
4. **Calling `TextBox` or `VirtualList` mutations off the frame/UI thread:** Enqueue raw touch packets into `TouchRingBuffer` (`TryEnqueue`) from input threads and drain them on the main render loop via `ProcessQueuedTouches()`.

---

## 5. Hands-On Exercise

Open [Lab 13](../labs/13_desktop_mobile_v2_layouts_lab.glnb) and complete Cell 3 (`GlacierOnnxEdgeRunner`), or build a small `Glacier.Mobile` verification test that attaches an `ImageView` or `Button` inside `SafeAreaView`, builds a `SemanticsTree` via `SemanticsTreeBuilder`, and asserts `SemanticsTree.HitTest(x, y)` returns the button inside its safe-area offset coordinates.

<details>
<summary>Worked Solution</summary>

```csharp
using System;
using Glacier.Mobile.Accessibility;
using Glacier.Mobile.Rendering;
using Glacier.Mobile.UI.Controls;
using Glacier.Mobile.UI.Layouts;

var btn = new Button("Deploy") { Width = 140f, Height = 44f };
var safe = new SafeAreaView { Content = btn };
safe.ApplyDisplayMetrics(DisplayMetrics.DefaultPhoneSafeArea);
safe.Measure(393f, 852f);
safe.Arrange(0f, 0f, 393f, 852f);

var tree = new SemanticsTreeBuilder().Build(safe);
// SafeArea top inset is 59f, so button starts at Y=59
SemanticsNode? hit = tree.HitTest(30f, 75f);
Console.WriteLine($"Hit={hit?.Role} label='{hit?.Label}' bounds={hit?.Bounds}");
```

</details>

---

## 6. Self-Check

1. **What distinguishes `SwapchainBackend.Auto` from `SwapchainBackend.Direct3D12` in `SwapchainFactory.Create`?**
   <details>
   <summary>Answer</summary>
   `Auto` probes the platform GPU swapchain and falls back to `SoftwareSwapchain` on headless or unsupported hosts (recording `LastFallbackReason`), whereas explicit GPU selections throw when requested hardware is absent.
   </details>

2. **How does `GestureArena` stop a scroll gesture from accidentally clicking a list item?**
   <details>
   <summary>Answer</summary>
   Once `PanGestureRecognizer` exceeds `TouchSlop` and wins `TryClaim(pointerId, pan)`, `GestureArena` calls `Reset()` on every competing recognizer registered on that `pointerId` (including `TapGestureRecognizer`).
   </details>

3. **Why does `GlacierOnnxEdgeRunner` require single-input / single-output graphs?**
   <details>
   <summary>Answer</summary>
   Its hot-path `Run(ReadOnlySpan<float> input, Span<float> output)` maps directly onto a pre-allocated single-input and single-output slot pair inside `ExecutionWorkspace` with `0 B` heap allocation.
   </details>

---

[Previous: Module 1 — Glacier.Onnx 2.0 Runtime](module-01.md) · [Track 5 Overview](../track_05_v2_edge_ui_graphics.md) · [Next: Module 3 — Vision 2.0 & Graphics 2.0](module-03.md)
