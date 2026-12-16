[Track 4: Desktop UIs, Accessibility & 6-Pillar QA](../track_04_glacier_uis_testing.md) · **Module 2 of 4**

# Module 2: In-Process Component & Headless Window Testing

- **Estimated Time:** 60 minutes
- **Packages & Repositories:** [`Glacier.Notebook`](https://github.com/ian-cowley/Glacier.Notebook) (`v2.0.0`), [`Glacier.Studio`](https://github.com/ian-cowley/Glacier.Studio), [`SpanCoder`](https://github.com/ian-cowley/SpanCoder), [`Glacier.Desktop`](https://github.com/ian-cowley/Glacier.Desktop) (`v2.0.0`), [`Glacier.Mobile`](https://github.com/ian-cowley/Glacier.Mobile) (`v2.0.0`)
- **Companion Lab & Reference:** [Lab 07: Retained UI Trees & 6-Pillar Quality Gates](../labs/07_ui_quality_gates_lab.glnb) · [Standards & Testing Playbook](../../STANDARDS_AND_TESTING.md)

---

## 1. Why This Matters

Clicking through desktop windows by hand misses regressions the moment a refactor breaks a binding, loses focus, or leaks state between tabs. Yet spinning up a full WebView2 window for every single unit test makes CI slow enough to brew coffee between assertions.

Glacier bridges that gap with Pillar 3 of its 6-Pillar UI Testing standard: fast, deterministic **in-process headless UI testing**. Blazor components mount directly inside `bunit` (`TestContext`), Avalonia windows mount under `[AvaloniaFact]` (`Avalonia.Headless.XUnit`), `Glacier.Desktop 2.0.0` trees render into `HeadlessWindowRenderer`, and `Glacier.Mobile 2.0.0` trees render into `HeadlessCompositor` (`HeadlessSwapchain`) without requiring a physical display.

---

## 2. Mental Model & Architecture

Each UI framework runs its real layout, state binding, and event pipeline inside the xUnit process, swapping only the OS window surface for an in-memory test driver.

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
    XUnit["xUnit Runner\ndotnet test -c Release"] --> Bunit["bunit TestContext\nPhotino.Blazor (Studio, Notebook)"]
    XUnit --> Av["[AvaloniaFact] + Dispatcher.UIThread\nAvalonia 11 (SpanCoder, Remote)"]
    XUnit --> Desk["HeadlessWindowRenderer\nGlacier.Desktop VisualNode Tree"]
    Bunit --> Dom["Rendered DOM + data-testid\nClick(), Input(), WaitForAssertion()"]
    Av --> Tree["Logical / Visual Tree\nInitializeLayout(), KeyDown, Close()"]
    Desk --> Fb["LinearFramebuffer\nVirtualDataGrid + DockPanel"]
```

---

## 3. Guided Walkthrough

### Pattern 1: `bunit` Component Testing (`Glacier.Notebook` & `Glacier.Studio`)

**Before (fragile string checks or manual clicks):** testing services without mounting Razor components leaves `.razor` event handlers (`@onclick`, `@oninput`) and conditional markup (`@if`) unverified.

**After (`NotebookUiTests.cs`):** create a `bunit` `TestContext`, set `ctx.JSInterop.Mode = JSRuntimeMode.Loose`, register real services (`NotebookWorkspaceService`), render `<NotebookMain />`, and drive real DOM elements via stable `data-testid` hooks:

```csharp
// Excerpt from Glacier.Notebook/tests/Glacier.Notebook.Tests/NotebookUiTests.cs
[Fact]
public void NotebookMain_RendersBrandMark_Starters_And_EmptyStateOnboarding()
{
    var (ctx, workspace) = CreateTestContext();
    using var bunit = ctx;
    var cut = bunit.RenderComponent<NotebookMain>();

    Assert.NotNull(cut.Find("svg.gn-crest"));
    Assert.NotNull(cut.Find("[data-testid='starter-01-quickstart']"));
    Assert.Equal("dark", cut.Find("[data-testid='notebook-shell']").GetAttribute("data-theme"));

    foreach (var cell in workspace.ActiveNotebook.Cells.ToList())
        cut.Find($"[data-testid='cell-delete-btn-{cell.Id}']").Click();

    Assert.NotNull(cut.Find("[data-testid='onboarding-empty-state']"));
    cut.Find("[data-testid='onboarding-open-help']").Click();
    Assert.NotNull(cut.Find("[data-testid='help-drawer']"));
}
```

When a button triggers asynchronous Roslyn compilation, `cut.WaitForAssertion(() => ...)` polls the DOM safely until the telemetry badge (`OK`, `ms`) and Variable Inspector items appear.

In `Glacier.Studio` (`UiChromeAndMojibakeAuditTests.cs` / `GlacierStudioUiComponentTests.cs`), always stub `IHttpClientFactory` with an offline `HttpMessageHandler` and pass `startBackgroundProber: false, autoDiscover: false, autoProbe: false` to `GlacierRuntimeLauncherService` so unit tests never wait on local ports or disk scans.

### Pattern 2: `[AvaloniaFact]` Headless Window Testing (`SpanCoder`)

Avalonia controls require `Dispatcher.UIThread` synchronization and deterministic cleanup so dirty documents do not block window teardown across tests:

```csharp
// Excerpt from Glacier.SpanCoder/src/SpanCoder.Tests/UiTests.cs
[AvaloniaFact]
public void TestEditorSettingsCanvasBinding()
{
    var window = new ShellWindow();
    try
    {
        window.InitializeLayout();
        var canvas = window.ActiveCanvas;
        Assert.NotNull(canvas);

        SettingsManager.Set("editor.fontSize", "20");
        Dispatcher.UIThread.RunJobs();
        Assert.Equal(26.0, canvas.LineHeight);
    }
    finally
    {
        CloseShellCleanly(window); // clears IsDirty, disposes canvases, calls window.Close() + RunJobs()
    }
}
```

Note that `SpanCoder.Tests` sets `DisableTestParallelization = true` in `TestAppBuilder.cs` because Avalonia's headless `Dispatcher.UIThread` and static `SettingsManager` state are shared per process.

### Pattern 3: Retained `Glacier.Desktop 2.0.0` & `Glacier.Mobile 2.0.0` Verification

`Glacier.Desktop 2.0.0` composes `DockPanel`, `FlexLayoutEngine`/`GridLayoutEngine` (`0 B` `LayoutCache`), `StatusBar`, `VirtualDataGrid` (with zero-copy index sort indirection and column resizing), and dual-path `IGpuSwapchain` (`D3D12Swapchain` DirectComposition dirty `Present1` at `0.162 ms/frame`, `VulkanSwapchain`, hardware-gated `MetalSwapchain`) alongside `HeadlessWindowRenderer` (`EnableTrimAnalyzer=true`, `EnableAotAnalyzer=true`, `0` IL warnings, `3.14 MB` `win-x64` Native AOT sample). Companion `Glacier.Mobile 2.0.0` verifies `VirtualList` (`0 B/frame`), `SemanticsTree` TalkBack/VoiceOver accessibility nodes, and `VulkanMobileSwapchain` (`0.036 ms/frame`) cleanly under CI:

```csharp
// Excerpt from Glacier.Ecosystem/training/labs/07_ui_quality_gates_lab.glnb
var df = PolarisGridBridge.CreateSyntheticBenchmarkFrame(100_000);
var grid = new VirtualDataGrid { SourceDataFrame = df };
var status = new StatusBar { Status = "Ready · 100,000 rows" };

var root = new DockPanel();
root.Add(status, DockPosition.Bottom);
root.Add(grid, DockPosition.Fill);
```

In `Glacier.Mobile 2.0.0`, `HeadlessCompositor` + `SafeAreaView` + `GestureArena` verify touch disambiguation (`TapGestureRecognizer` vs. `PanGestureRecognizer`), `VirtualList` recycling, and `SemanticsTree` export without touching an Android emulator (see [Lab 13](../labs/13_desktop_mobile_v2_layouts_lab.glnb)).

Run both headless UI test suites and collect Cobertura coverage:

```powershell
dotnet test Glacier.Notebook/tests/Glacier.Notebook.Tests/Glacier.Notebook.Tests.csproj -c Release --filter "Category=UI"
dotnet test Glacier.Studio/tests/Glacier.Studio.Tests/Glacier.Studio.Tests.csproj -c Release --filter "Category=Unit" --collect:"XPlat Code Coverage"
```

Expected output:

```text
Passed!  - Failed: 0, Passed: ..., Skipped: 0 - Glacier.Notebook.Tests.dll
Attachments: ...\coverage.cobertura.xml
```

---

## 4. Common Pitfalls & Debugging

1. **Forgetting `JSRuntimeMode.Loose` in `bunit`:** Razor components calling `IJSRuntime.InvokeVoidAsync("glacierStudio.copyText", ...)` throw `JSRuntimeUnhandledInvocationException` unless `ctx.JSInterop.Mode = JSRuntimeMode.Loose` or explicit `SetupVoid` stubs are registered.
2. **Parallelizing `[AvaloniaFact]` tests on macOS/Linux:** Concurrent Avalonia tests racing on `Dispatcher.UIThread` fail intermittently. Keep sequential test execution (`DisableTestParallelization = true`) when tests mutate global UI state.
3. **Leaving `doc.IsDirty = true` during `window.Close()`:** Closing a window with unsaved buffers can trigger `SaveChangesDialog` and hang teardown. Reset `IsDirty = false` and flush `Dispatcher.UIThread.RunJobs()` in `finally`.
4. **Live background timers or HTTP probes inside `bunit` tests:** Unstubbed `GlacierRuntimeLauncherService` background loops keep probing `:5055` or `:8080` and cause test flakiness. Disable background probing in test factories.

---

## 5. Hands-On Exercise

Open [Lab 07](../labs/07_ui_quality_gates_lab.glnb) and inspect Cell 1 (`DockPanel` + `VirtualDataGrid` + `StatusBar`). Extend the snippet below to write an xUnit `bunit` test skeleton for a Blazor shell component `<MyShell />` that:

1. Registers `JSRuntimeMode.Loose`.
2. Asserts `[data-testid='help-drawer']` does not exist initially (`Assert.Empty(cut.FindAll(...))`).
3. Clicks `[data-testid='toolbar-help-btn']` and verifies `[data-testid='help-drawer']` renders with `role="dialog"`.

<details>
<summary>Worked Solution</summary>

```csharp
using Bunit;
using Xunit;

public sealed class HelpDrawerTests
{
    [Fact]
    public void HelpDrawer_OpensOnToolbarClick()
    {
        using var ctx = new TestContext();
        ctx.JSInterop.Mode = JSRuntimeMode.Loose;

        var cut = ctx.RenderComponent<MyShell>();
        Assert.Empty(cut.FindAll("[data-testid='help-drawer']"));

        cut.Find("[data-testid='toolbar-help-btn']").Click();

        var drawer = cut.Find("[data-testid='help-drawer']");
        Assert.Equal("dialog", drawer.GetAttribute("role"));
    }
}
```

</details>

---

## 6. Self-Check

1. **When should a `bunit` test use `cut.WaitForAssertion(...)` instead of a plain `Assert` right after `.Click()`?**
   <details>
   <summary>Answer</summary>
   Whenever the click handler kicks off async work (such as `RoslynNotebookKernel.ExecuteCellAsync` or async `StateHasChanged` re-renders), `WaitForAssertion` waits cleanly for the updated DOM without arbitrary `Task.Delay` sleeps.
   </details>

2. **Why does `SpanCoder.Tests` wrap `[AvaloniaFact]` bodies in `try / finally` calling `CloseShellCleanly(window)`?**
   <details>
   <summary>Answer</summary>
   Even if an assertion fails, `finally` clears `IsDirty` flags, disposes native editor resources, closes `ShellWindow`, and pumps `Dispatcher.UIThread.RunJobs()` so subsequent tests start with a clean UI thread.
   </details>

3. **What test trait separates fast in-process `bunit` tests from live WebView2 Playwright tests in `Glacier.Studio` and `Glacier.Notebook`?**
   <details>
   <summary>Answer</summary>
   In-process tests carry `[Trait("Category", "Unit")]` or `[Trait("Category", "UI")]`, whereas live browser/WebView2 runs carry `[Trait("Category", "E2E")]` and gate on `GLACIER_RUN_E2E=1`.
   </details>

---

[Previous: Module 1 — Brand System & Help-First UX](module-01.md) · [Track 4 Overview](../track_04_glacier_uis_testing.md) · [Next: Module 3 — Automated Chrome, Mojibake & Accessibility Audits](module-03.md)
