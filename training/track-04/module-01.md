[Track 4: Desktop UIs, Accessibility & 6-Pillar QA](../track_04_glacier_uis_testing.md) · **Module 1 of 4**

# Module 1: Matte Obsidian Brand System, `GlacierBrandMark` & Help-First UX

- **Estimated Time:** 60 minutes
- **Packages & Repositories:** [`Glacier.Studio`](https://github.com/ian-cowley/Glacier.Studio), [`Glacier.Notebook`](https://github.com/ian-cowley/Glacier.Notebook) (`v2.0.0`), [`Glacier.Desktop`](https://github.com/ian-cowley/Glacier.Desktop) (`v2.0.0`)
- **Companion Lab & Reference:** [Lab 07: Retained UI Trees & 6-Pillar Quality Gates](../labs/07_ui_quality_gates_lab.glnb) · [Standards & Testing Playbook](../../STANDARDS_AND_TESTING.md)

---

## 1. Why This Matters

Desktop AI tools lose visual discipline fast when every pane invents its own colors, font sizes, or icon glyphs. Hardcoded Tailwind blues (`#3b82f6`), low-contrast gray timestamps (`#6b7280`), decorative emoji chrome, and free-form CSS strings injected from settings turn a dark engineering workspace into something resembling a 2009 browser toolbar.

Glacier UI shells avoid that drift by locking every visual surface behind a strict token contract. Surface backgrounds stay anchored to **Matte Obsidian** (`#0f1014`), interactive accents route through an allowlisted **Glacial Cyan** (`#06b6d4`) preset table, brand marks render from one three-facet SVG geometry (`GlacierBrandMark`), and every shell ships an offline searchable help drawer that closes cleanly on `Escape`.

---

## 2. Mental Model & Architecture

User preference changes flow through a sealed four-variable contract before touching the DOM, separating user input from arbitrary stylesheet injection.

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
    Pref["User Preset / Theme\n'cyan' | 'emerald' | 'amber' | 'violet' | 'rose'"] --> ThemeSvc["StudioThemeService / NotebookThemeService\nNormalizePresetId + SafeHexColorRegex"]
    ThemeSvc -->|"Strictly 4 Hex CSS Vars"| Interop["studioInterop.js / notebookInterop.js\nALLOWED_ACCENT_VARS + zero eval"]
    Interop --> Root[":root / [data-theme='light']\n--bg-base #0f1014 + color-mix() borders"]
    Root --> Mark["GlacierBrandMark.razor\n64x64 3-Facet SVG Crest"]
    Root --> Help["HelpDrawer (? / F1)\nSearch + Escape Dismissal"]
```

### Matte Obsidian & Glacial Cyan Token Matrix

| Token | Dark (Obsidian) | Light (Slate) | Contrast & Usage Rule |
| :--- | :--- | :--- | :--- |
| `--bg-base` | `#0f1014` | `#f8fafc` | Primary canvas and splash background |
| `--bg-panel` | `#131419` | `#f1f5f9` | Sidebar and auxiliary drawer surfaces |
| `--bg-elevated` | `#181a20` | `#ffffff` | Cards, popovers, and modal containers |
| `--text-primary` | `#e5e7eb` | `#0f172a` | Primary prose (`15.6:1` dark, `17.4:1` light) |
| `--text-muted` | `#8b93a3` | `#475569` | Timestamps and hints (`~6.0:1` on `#0f1014`, replacing `#6b7280`) |
| `--accent-primary` | `#06b6d4` | `#0891b2` | Focus rings, active borders, right crest facet |
| `--accent-text` | `#22d3ee` | `#0e7490` | Links and active badges (`~10.9:1` dark, `~5.1:1` light) |
| `--accent-on-primary` | `#06131a` | `#ffffff` | Ink on solid `--accent-primary` buttons (`#ffffff` on `#06b6d4` fails AA at `2.4:1`; `#06131a` reaches `~8.4:1`) |

---

## 3. Guided Walkthrough

### Before vs. After: Theme Variable Injection

**Before (unsafe CSS string interpolation):** accepting raw CSS colors or Tailwind defaults from user preferences lets malformed strings break layout or sneak unintended styles into WebView2.

**After (`StudioThemeService.GetCssVariables`):** `Glacier.Studio` restricts preset IDs to five allowlisted palettes (`cyan`, `emerald`, `amber`, `violet`, `rose`, mapping aliases `"glacial"`, `"ice"`, and `"glacial-cyan"` to `"cyan"`), validates every hex value against `^#[0-9a-fA-F]{6}([0-9a-fA-F]{2})?$`, and emits strictly four CSS variables. Derived borders compute purely in CSS via `color-mix(in srgb, var(--accent-primary) 32%, transparent)`.

```csharp
// Excerpt from Glacier.Studio/src/Glacier.Studio/Services/GlacierStudio/StudioThemeService.cs
public static IReadOnlyDictionary<string, string> GetCssVariables(string? rawId, bool isLightTheme = false)
{
    var preset = GetPresetOrDefault(rawId);
    string primary = isLightTheme ? preset.LightPrimaryHex : preset.DarkPrimaryHex;
    string hover   = isLightTheme ? preset.LightHoverHex   : preset.DarkHoverHex;
    string text    = isLightTheme ? preset.LightTextHex    : preset.DarkTextHex;
    string subtle  = isLightTheme ? preset.LightSubtleHex  : preset.DarkSubtleHex;

    return new Dictionary<string, string>(4, StringComparer.Ordinal)
    {
        ["--accent-primary"] = ValidateSafeHex(primary),
        ["--accent-hover"]   = ValidateSafeHex(hover),
        ["--accent-text"]    = ValidateSafeHex(text),
        ["--accent-subtle"]  = ValidateSafeHex(subtle)
    };
}
```

### Canonical `GlacierBrandMark` & Help-First UX

`GlacierBrandMark.razor` renders the three-facet angular crest inside a `viewBox="0 0 64 64"` SVG without strokes or neon drop-shadows. When `Decorative="true"` (for example inside `StudioSidebar` beside text `"Glacier Studio"`), it sets `aria-hidden="true"` and omits `role="img"`; when standalone (`AriaLabel="Glacier Software"`), it exposes `role="img"`.

```xml
<!-- Canonical 3-facet Glacier Crest (viewBox="0 0 64 64") -->
<path d="M32 6 L8 56 L22 56 L32 27 Z" fill="var(--accent-text, #22d3ee)" />
<path d="M32 6 L56 56 L42 56 L32 27 Z" fill="var(--accent-primary, #06b6d4)" />
<path d="M32 35 L25 56 L39 56 Z" fill="var(--accent-hover, #0891b2)" />
```

Every Glacier app pairs that clean visual header with built-in offline help and predictable keyboard dismissal:

- **`Glacier.Notebook` (`v2.0.0`):** Empty notebooks display `[data-testid='onboarding-empty-state']` with one-click buttons for adding C# cells, loading the quickstart, or opening `[data-testid='help-drawer']` (`?` / `F1`, `role="dialog"`, `aria-modal="true"`), while the toolbar exposes Reactive DAG vs. `Linear` mode (`toolbar-exec-mode`), Roslyn IntelliSense (`Ctrl+Space` / `Ctrl+I`), and two-way widgets (`Slider`, `Dropdown`, `Toggle`, `TextInput`).
- **`Glacier.Desktop` (`v2.0.0`):** Ships dual-path `IGpuSwapchain` (`D3D12Swapchain` DirectComposition `Present1`, `VulkanSwapchain`, hardware-gated `MetalSwapchain`), Taffy-grade `FlexLayoutEngine`/`GridLayoutEngine`, `PerMonitorV2` DPI (`DisplayScaleInfo`, `IDpiAwareWindow`), `OpenTypeShaper` text shaping with `Imm32` IME composition, and an interactive widget kit (`TextBox`, `ScrollView`, `ComboBox`, `TreeView`, `SplitView`, `TabControl`, `Slider`, `CheckBox`, `DialogOverlay`).
- **`Glacier.Studio`:** Pressing `Ctrl+K` opens `CommandPaletteModal`, `Ctrl+,` opens Settings, and pressing `Escape` dismisses active modals cleanly.

Run the theme and UI component tests locally in `Glacier.Studio`:

```powershell
dotnet test Glacier.Studio/tests/Glacier.Studio.Tests/Glacier.Studio.Tests.csproj -c Release --filter "FullyQualifiedName~StudioRoutinesAndThemesTests"
```

Expected output:

```text
Passed!  - Failed: 0, Passed: ..., Skipped: 0, Total: ..., Duration: < 2 s - Glacier.Studio.Tests.dll
```

---

## 4. Common Pitfalls & Debugging

1. **White text on `--accent-primary` (`#06b6d4`):** `#ffffff` on Glacial Cyan achieves only `2.4:1` contrast and fails WCAG AA. Always pair solid cyan CTA buttons with `#06131a` (`--accent-on-primary`, `~8.4:1`) in dark mode.
2. **Legacy muted gray `#6b7280` on Obsidian `#0f1014`:** Drops below `4.5:1` for small labels and timestamps. Use `--text-muted: #8b93a3` (`~6.0:1`).
3. **Leaking Tailwind blue `#3b82f6` in new components:** Copy-pasted badge or diff styles often reintroduce `#3b82f6` or `rgba(59, 130, 246, ...)`. Reference `var(--accent-subtle)` and `var(--accent-border)` instead so all five presets stay consistent.
4. **Adding a 5th CSS variable to `GetCssVariables`:** Both `StudioThemeService` tests and `studioInterop.js` (`ALLOWED_ACCENT_VARS`) enforce strictly four keys. Compute secondary tints in CSS with `color-mix(...)`.

---

## 5. Hands-On Exercise

Write a static theme-guard helper `ValidateThemePacket(IReadOnlyDictionary<string, string> vars)` that accepts a theme dictionary and throws `InvalidOperationException` if:

1. The dictionary does not contain strictly the four allowlisted variable names (`--accent-primary`, `--accent-hover`, `--accent-text`, `--accent-subtle`).
2. Any value fails the hex regex `^#[0-9a-fA-F]{6}([0-9a-fA-F]{2})?$`.
3. Any value equals retired Tailwind blue (`#3b82f6`, `#2563eb`, `#60a5fa`).

<details>
<summary>Worked Solution</summary>

```csharp
using System;
using System.Collections.Generic;
using System.Text.RegularExpressions;

public static class ThemeGuard
{
    private static readonly HashSet<string> AllowedKeys = new(StringComparer.Ordinal)
    {
        "--accent-primary", "--accent-hover", "--accent-text", "--accent-subtle"
    };

    private static readonly HashSet<string> RetiredBlues = new(StringComparer.OrdinalIgnoreCase)
    {
        "#3b82f6", "#2563eb", "#60a5fa"
    };

    private static readonly Regex SafeHex = new(@"^#[0-9a-fA-F]{6}([0-9a-fA-F]{2})?$", RegexOptions.Compiled);

    public static void ValidateThemePacket(IReadOnlyDictionary<string, string> vars)
    {
        if (vars.Count != AllowedKeys.Count)
            throw new InvalidOperationException($"Expected {AllowedKeys.Count} CSS variables, got {vars.Count}.");

        foreach (var (key, val) in vars)
        {
            if (!AllowedKeys.Contains(key))
                throw new InvalidOperationException($"Disallowed CSS variable '{key}'.");
            if (!SafeHex.IsMatch(val))
                throw new InvalidOperationException($"Unsafe hex color '{val}' for '{key}'.");
            if (RetiredBlues.Contains(val))
                throw new InvalidOperationException($"Retired Tailwind blue '{val}' is not allowed.");
        }
    }
}
```

</details>

---

## 6. Self-Check

1. **Why does `GlacierBrandMark` switch between `aria-hidden="true"` and `role="img"`?**
   <details>
   <summary>Answer</summary>
   When `Decorative="true"` beside visible text like `"Glacier Studio"`, `aria-hidden="true"` keeps screen readers from announcing a redundant graphic. When used standalone in an About header, `role="img"` and `AriaLabel` announce the brand mark cleanly.
   </details>

2. **Why does `--accent-on-primary` use `#06131a` instead of `#ffffff` in dark mode?**
   <details>
   <summary>Answer</summary>
   White text (`#ffffff`) over `#06b6d4` yields only `2.4:1` contrast, failing WCAG AA (`4.5:1`), whereas dark `#06131a` achieves `~8.4:1`.
   </details>

3. **How are derived accent borders styled without breaking the 4-variable interop contract?**
   <details>
   <summary>Answer</summary>
   CSS rules compute `--accent-border: color-mix(in srgb, var(--accent-primary) 32%, transparent);` directly from the validated `--accent-primary` variable.
   </details>

---

[Previous: Track 4 Overview](../track_04_glacier_uis_testing.md) · [Track 4 Overview](../track_04_glacier_uis_testing.md) · [Next: Module 2 — In-Process Component & Headless Window Testing](module-02.md)
