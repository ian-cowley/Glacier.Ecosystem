# Track 4: Desktop UIs, Accessibility & 6-Pillar QA

![Track 4: Glacier UIs & Quality Gates](assets/track04_uis.jpg)

**Estimated Time:** 4 hours · **Format:** 4 Hands-On Modules + 2 Guided `.glnb` Labs

This track moves from visual design tokens (**Matte Obsidian** and **Glacial Cyan**) through in-process `bunit` and `[AvaloniaFact]` testing, automated source and DOM hygiene scans, live Playwright WebView2 E2E verification, and span-level security audits.

## Prerequisites

- Blazor (`Photino.Blazor`) or `Avalonia 11` fundamentals
- Familiarity with `xUnit` and the [Standards & Testing Playbook](../STANDARDS_AND_TESTING.md)
- Optional Chromium / Edge WebView2 install for Module 4 live CDP checks

---

## Learning Progression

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
    M1["Module 1\nObsidian Tokens & Help UX"] --> M2["Module 2\nbunit + Avalonia.Headless"]
    M2 --> M3["Module 3\nChrome, Mojibake & A11y"]
    M3 --> M4["Module 4\nPlaywright CDP, Codec & PQC"]
```

## Course Modules

| Module | Topic & Core Tools | Companion Lab / Suites | Time |
| :--- | :--- | :--- | :---: |
| **[Module 1: Matte Obsidian Brand System & Help-First UX](track-04/module-01.md)** | `--bg-base`, `StudioThemeService` 4-var allowlist, `GlacierBrandMark`, `HelpDrawer` + `Escape` | [Lab 07](labs/07_ui_quality_gates_lab.glnb) · `StudioRoutinesAndThemesTests` | 60 min |
| **[Module 2: In-Process Component & Headless Window Testing](track-04/module-02.md)** | `bunit` (`NotebookUiTests`, `GlacierStudioUiComponentTests`), `[AvaloniaFact]`, `Glacier.Desktop` | [Lab 07](labs/07_ui_quality_gates_lab.glnb) · `NotebookUiTests`, `SpanCoder.Tests` | 60 min |
| **[Module 3: Automated Chrome, Mojibake & A11y Audits](track-04/module-03.md)** | `UiChromeAndMojibakeAuditTests`, `UiChromeAndA11yAuditTests`, `#3b82f6` / `eval()` / ARIA scans | [Lab 07](labs/07_ui_quality_gates_lab.glnb) · `UiChromeAndResourceAuditTests` | 60 min |
| **[Module 4: Live Playwright CDP E2E, Codec & PQC Audits](track-04/module-04.md)** | `ConnectOverCDPAsync`, `1280x800`/`1480x940`/`110%` zoom, `Glacier.Codec`, `Glacier.Shield` | [Lab 10](labs/10_codec_and_shield_lab.glnb) · `GlacierStudioWebViewE2ETests` | 60 min |

---

## Mapping Modules to Glacier's 6-Pillar UI Standard

| Quality Pillar | What Gets Checked | Covered In |
| :--- | :--- | :--- |
| **1. Cobertura Coverage** | Line and branch coverage via `--collect:"XPlat Code Coverage"` | Module 2 |
| **2. Unit & Boundary Tests** | Theme variable allowlists, routine persistence, state reducers | Modules 1 & 2 |
| **3. In-Process Headless UI** | `bunit` (`TestContext`), `[AvaloniaFact]`, `HeadlessWindowRenderer` | Module 2 |
| **4. Chrome & A11y Audit** | Zero `TODO`/`TBD`, zero mojibake, zero `#3b82f6`, zero `eval()`, valid ARIA | Module 3 |
| **5. Live Browser / WebView2 E2E** | `ConnectOverCDPAsync`, `1280x800` / `1480x940` overflow, `110%` zoom, `Escape` | Module 4 |
| **6. Clean Process & Security** | `Kill(entireProcessTree: true)`, `Glacier.Codec`, `Glacier.Shield`, `security_check.py` | Module 4 |

---

## Quick Verification Commands

Run the core headless UI, chrome-audit, and security checks locally in Release configuration:

```powershell
dotnet test Glacier.Notebook/tests/Glacier.Notebook.Tests/Glacier.Notebook.Tests.csproj -c Release --filter "Category=UI"
dotnet test Glacier.Studio/tests/Glacier.Studio.Tests/Glacier.Studio.Tests.csproj -c Release --filter "Category=Unit" --collect:"XPlat Code Coverage"
python scripts/security_check.py Glacier.Studio
```

To execute the live WebView2 Playwright walkthrough after building `Glacier.Studio` in Release:

```powershell
$env:GLACIER_RUN_E2E = "1"
dotnet test Glacier.Studio/tests/Glacier.Studio.Tests/Glacier.Studio.Tests.csproj -c Release --filter "Category=E2E"
```

---

## Repositories Covered

- [`Glacier.Studio`](https://github.com/ian-cowley/Glacier.Studio) — Photino.Blazor desktop AI IDE and theme/E2E reference
- [`Glacier.Notebook`](https://github.com/ian-cowley/Glacier.Notebook) (`v2.0.0`) — Reactive DAG Roslyn C# + `Sql 2.0` notebook IDE with Roslyn IntelliSense, widgets, `bunit`, and A11y suites
- [`Glacier.Desktop`](https://github.com/ian-cowley/Glacier.Desktop) (`v2.0.0`) — retained-mode `IGpuSwapchain` (D3D12/Vulkan/Metal) UI tree, Flexbox/Grid, widget kit, and resource audit tests
- [`Glacier.Mobile`](https://github.com/ian-cowley/Glacier.Mobile) (`v2.0.0`) — Native AOT mobile UI tree, `VulkanMobileSwapchain`, `SemanticsTree` TalkBack/VoiceOver accessibility, and `GlacierOnnxEdgeRunner`
- [`SpanCoder`](https://github.com/ian-cowley/SpanCoder) — out-of-process Avalonia 11 IDE with `[AvaloniaFact]` headless tests
- [`Glacier.Codec`](https://github.com/ian-cowley/Glacier.Codec) & [`Glacier.Shield`](https://github.com/ian-cowley/Glacier.Shield) — zero-alloc span cryptography, ML-KEM, and read-only PQC scanning

Next: start [Module 1: Matte Obsidian Brand System & Help-First UX](track-04/module-01.md) or review [Use Case 05: Real-Time Telemetry Cockpit](../use-cases/05_realtime_telemetry_cockpit.md).
