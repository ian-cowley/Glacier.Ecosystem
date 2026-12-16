[Track 4: Desktop UIs, Accessibility & 6-Pillar QA](../track_04_glacier_uis_testing.md) · **Module 3 of 4**

# Module 3: Automated Chrome, Mojibake & Accessibility Audits

- **Estimated Time:** 60 minutes
- **Packages & Repositories:** [`Glacier.Studio`](https://github.com/ian-cowley/Glacier.Studio), [`Glacier.Notebook`](https://github.com/ian-cowley/Glacier.Notebook) (`v2.0.0`), [`Glacier.Desktop`](https://github.com/ian-cowley/Glacier.Desktop) (`v2.0.0`), [`SpanCoder`](https://github.com/ian-cowley/SpanCoder)
- **Companion Lab & Reference:** [Lab 07: Retained UI Trees & 6-Pillar Quality Gates](../labs/07_ui_quality_gates_lab.glnb) · [Standards & Testing Playbook](../../STANDARDS_AND_TESTING.md)

---

## 1. Why This Matters

A UI test suite that only checks happy-path button clicks still misses the bugs users spot in five seconds: a leftover `TODO` label inside a secondary settings tab, a UTF-8 arrow (`→`) double-decoded into `â†’` mojibake, an `eval(...)` call hidden in a helper script, or an icon-only toolbar button missing `aria-label`.

Pillar 4 of Glacier's UI standard automates both **source-file hygiene** and **rendered DOM accessibility** in plain xUnit tests. Every `.razor`, `.css`, `.js`, `.html`, and `.cs` UI file plus every rendered drawer and modal tab gets scanned on every `-c Release` test run—including `Glacier.Notebook 2.0.0`, `Glacier.Vision 2.0.0`, `Glacier.Scrape 2.0.0`, `Glacier.Desktop 2.0.0`, and `Glacier.Game 2.0.0`.

---

## 2. Mental Model & Architecture

Pillar 4 runs two complementary passes: a static scan across raw UI sources on disk, followed by a live `bunit` traversal that opens every drawer tab and modal dialog to inspect the rendered DOM.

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
    Src["Source Tree\n.razor .css .js .html .cs"] --> Static["Static Hygiene Scan\nPlaceholders, Mojibake, #3b82f6, JS eval()"]
    Render["bunit Render Tree\nMain + 5 Drawer Tabs + 6 Settings Tabs"] --> Dom["Rendered DOM Audit\nLandmarks, role='dialog', aria-label"]
    Static --> Gate["xUnit Release Gate\n0 findings required"]
    Dom --> Gate
```

---

## 3. Guided Walkthrough

### Static Chrome, Mojibake & `eval` Scanning

**Before (manual visual spot-checks):** reviewers catch broken UTF-8 encoding or stray `Placeholder` copy only when opening the exact dialog where it hides.

**After (`UiChromeAndMojibakeAuditTests` & `UiChromeAndA11yAuditTests`):** source scans inspect every UI source file outside `bin/` and `obj/` against explicit marker tables:

```csharp
// Excerpt from Glacier.Studio/tests/Glacier.Studio.Tests/UiChromeAndMojibakeAuditTests.cs
private static readonly string[] BrokenPlaceholders = ["TODO", "TBD", "Placeholder", "???"];
private static readonly string[] MojibakeMarkers    = ["âš¡", "ðŸ", "â†", "â–", "â€", "Ã—", "\uFFFD"];
private static readonly string[] TailwindBlueMarkers = ["#3b82f6", "#2563eb", "#60a5fa"];
private static readonly Regex JsEvalRegex = new(@"(?<![.\w])(?:eval|Function)\s*\(", RegexOptions.Compiled);
```

Notice two subtle details in the real test implementations:

1. **HTML `placeholder="..."` attribute exemption:** `UiChromeAndMojibakeAuditTests` strips `placeholder="..."` and `::placeholder` via regex before checking `"Placeholder"`, so legitimate `<input placeholder="Search...">` hints pass while unreplaced `"Placeholder"` labels fail.
2. **Code-constructed test strings:** `Glacier.Desktop/tests/Glacier.Desktop.Tests/UiChromeAndResourceAuditTests.cs` writes `"TO" + "DO"`, `"TB" + "D"`, and `"Place" + "holder"` in the test source itself so a self-audit never flags the test project's own marker constants.

### Rendered DOM Landmarks & Dialog Accessibility

Static file scans cannot verify dynamically assembled buttons or conditional dialogs. Both `Glacier.Studio` (`RenderedDom_AllDrawersAndModals_HaveValidAriaLabelsLandmarksAndZeroBrokenText`) and `Glacier.Notebook` (`RenderedDom_EnforcesLandmarksAriaLabelsTooltipsAndBrandCrest`) render the live root component and walk every panel:

```csharp
// Excerpt from Glacier.Notebook/tests/Glacier.Notebook.Tests/UiChromeAndA11yAuditTests.cs
var toolbar = cut.Find("header.gn-toolbar");
Assert.Equal("toolbar", toolbar.GetAttribute("role"));
Assert.False(string.IsNullOrWhiteSpace(toolbar.GetAttribute("aria-label")));

var sidebar = cut.Find("aside.gn-sidebar");
Assert.False(string.IsNullOrWhiteSpace(sidebar.GetAttribute("aria-label")));
Assert.NotNull(cut.Find("main.gn-canvas"));

cut.Find("[data-testid='toolbar-help-btn']").Click();
var dialog = cut.Find("[data-testid='help-drawer']");
Assert.Equal("dialog", dialog.GetAttribute("role"));
Assert.Equal("true", dialog.GetAttribute("aria-modal"));
```

Every icon-only button (`string.IsNullOrWhiteSpace(btn.TextContent.Trim())`) must expose a non-empty `aria-label`, and every modal container must carry `role="dialog"`, `aria-modal="true"`, and a descriptive `aria-label`.

Run the Pillar 4 audit suites locally:

```powershell
dotnet test Glacier.Studio/tests/Glacier.Studio.Tests/Glacier.Studio.Tests.csproj -c Release -p:NuGetAudit=false --filter "FullyQualifiedName~UiChromeAndMojibakeAuditTests"
dotnet test Glacier.Notebook/tests/Glacier.Notebook.Tests/Glacier.Notebook.Tests.csproj -c Release -p:NuGetAudit=false --filter "FullyQualifiedName~UiChromeAndA11yAuditTests"
dotnet test Glacier.Desktop/tests/Glacier.Desktop.Tests/Glacier.Desktop.Tests.csproj -c Release -p:NuGetAudit=false --filter "FullyQualifiedName~UiChromeAndResourceAuditTests"
```

Expected output:

```text
Passed!  - Failed: 0, Passed: 2, Skipped: 0, Total: 2 - Glacier.Studio.Tests.dll
Passed!  - Failed: 0, Passed: 2, Skipped: 0, Total: 2 - Glacier.Notebook.Tests.dll
```

---

## 4. Common Pitfalls & Debugging

1. **Flagging legitimate HTML `<input placeholder="Search...">` or CSS `::placeholder`:** A naive `Contains("Placeholder")` check fails on standard HTML forms. Strip `placeholder="..."` and `::placeholder` first with a case-insensitive regex.
2. **Checking `obj/` or `bin/` generated assets:** Build artifacts contain compiler-emitted `.g.cs` and bundled CSS copies. Always filter out `obj` and `bin` path segments when enumerating source directories.
3. **False positives from `.eval` method names in C# or JS:** A bare `\beval\s*\(` regex flags safe C# helpers like `obj.eval(...)`. Use negative lookbehind `(?<![.\w])(?:eval|Function)\s*\(` so only standalone `eval(...)` or `Function(...)` triggers fail.
4. **Testing only the initial landing tab:** Secondary drawers (`agents`, `doc`, `console`, `graph`, `telemetry`) and settings tabs (`general` through `security`) stay hidden until clicked. Programmatically open each tab in `bunit` and inspect its DOM.

---

## 5. Hands-On Exercise

Extend the audit helper below so it scans a Blazor `.razor` / `.js` / `.css` string for:

1. Retired Tailwind blue hexes (`#3b82f6`, `#2563eb`, `#60a5fa`).
2. UTF-8 mojibake (`\uFFFD`, `â†`, `âš¡`).
3. Standalone JS `eval(` or `Function(` calls (ignoring `helper.eval(...)`).
4. Any `<button>` without inner text that also lacks `aria-label`.

<details>
<summary>Worked Solution</summary>

```csharp
using System;
using System.Text.RegularExpressions;

public static class MiniChromeAuditor
{
    private static readonly Regex EvalRe = new(@"(?<![.\w])(?:eval|Function)\s*\(", RegexOptions.Compiled);
    private static readonly Regex IconBtnRe = new(@"<button(?<attrs>[^>]*)>\s*</button>", RegexOptions.Compiled | RegexOptions.IgnoreCase);

    public static void AuditSnippet(string content)
    {
        foreach (string blue in new[] { "#3b82f6", "#2563eb", "#60a5fa" })
            if (content.Contains(blue, StringComparison.OrdinalIgnoreCase))
                throw new InvalidOperationException($"Tailwind blue leak: {blue}");

        foreach (string bad in new[] { "\uFFFD", "â†", "âš¡" })
            if (content.Contains(bad, StringComparison.Ordinal))
                throw new InvalidOperationException($"Mojibake detected: {bad}");

        if (EvalRe.IsMatch(content))
            throw new InvalidOperationException("Forbidden JS eval/Function detected.");

        foreach (Match m in IconBtnRe.Matches(content))
        {
            string attrs = m.Groups["attrs"].Value;
            if (!attrs.Contains("aria-label=", StringComparison.OrdinalIgnoreCase))
                throw new InvalidOperationException($"Icon button missing aria-label: {m.Value}");
        }
    }
}
```

</details>

---

## 6. Self-Check

1. **Why do `Glacier.Studio` and `Glacier.Notebook` scan both static source files AND the `bunit`-rendered DOM?**
   <details>
   <summary>Answer</summary>
   Static scans catch CSS color leaks, `eval()`, and source comments across every file regardless of conditional branches, while `bunit` DOM audits catch missing runtime `aria-label` values, unlabelled dynamic icon buttons, and broken modal landmark roles.
   </details>

2. **Why does `UiChromeAndMojibakeAuditTests` inspect `drawerTabs` and `settingsTabs` in a loop?**
   <details>
   <summary>Answer</summary>
   Inactive Razor modal tabs and inspector panels do not mount into the DOM until selected; iterating through all tab IDs guarantees every rendered control passes accessibility and mojibake checks.
   </details>

3. **How do you keep a static audit test from failing on its own placeholder constants?**
   <details>
   <summary>Answer</summary>
   Scan only `src/` (and `samples/`) rather than `tests/`, or split literal marker strings in test definitions (`"TO" + "DO"`).
   </details>

---

[Previous: Module 2 — In-Process Component & Headless Window Testing](module-02.md) · [Track 4 Overview](../track_04_glacier_uis_testing.md) · [Next: Module 4 — Live Playwright CDP E2E, Span Cryptography & PQC Readiness](module-04.md)
