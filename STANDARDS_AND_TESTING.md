# Engineering Standards & Testing Playbook

Every repository in the Glacier Ecosystem follows four binding engineering disciplines.

---

## 1. Documentation Standard (`GLACIER-STD-DOCS-001`)

Repositories organize knowledge across the four Diátaxis quadrants plus an Arc42 architecture blueprint:
- **Root Documents:** `README.md`, `ARCHITECTURE.md` (with S1000D-style `DMC-GLACIER-<REPO>-040-001` header and all 12 Arc42 sections), `USAGE.md`, and `BENCHMARKS.md` (measured numbers only).
- **Modular Docs (`docs/`):** `tutorials/`, `how-to/`, `reference/`, and `explanation/`.
- **ASD-STE100 Precision:** Short active-voice sentences ($\le 20$ words for steps, $\le 25$ words for descriptions), imperative procedures, dark-theme C4 Mermaid diagrams (`#0f1014`, `#181a20`, `#06b6d4`), and zero ambiguous filler (`utilize`, `ensure`, `prior to`, `subsequent to`, `in order to`, `terminate`, `perform`, `leverage`).

---

## 2. Zero-Allocation, Native AOT & Honest Hardware Gates

Hot-path libraries (`Glacier.Sci`, `Glacier.Vision`, `Glacier.Scrape`, `Glacier.Polaris`, `Glacier.Tensor`, `Glacier.Onnx`, `Glacier.Formats`, `Glacier.Vector`, `Glacier.Gpu`, `Glacier.Codec`) verify three invariants in automated Release tests:
1. **Zero Warnings & AOT/Trim Analyzers:** `<TreatWarningsAsErrors>true</TreatWarningsAsErrors>`, `<IsAotCompatible>true</IsAotCompatible>`, `<EnableTrimAnalyzer>true</EnableTrimAnalyzer>`, and `<EnableAotAnalyzer>true</EnableAotAnalyzer>` (`0` `IL2xxx`/`IL3xxx` warnings across `v2.0.0` packages).
2. **Measured `0 B` Steady State:** Warm up once, then wrap iterations inside `GC.GetAllocatedBytesForCurrentThread()` and assert `0L` bytes allocated on the managed heap.
3. **Honest Hardware Gating:** Explicit GPU targets (`GpuTarget.Nvidia`, `GpuTarget.Amd`, `GpuTarget.Vulkan`, `GpuTarget.DualGpu`, and Apple `MetalComputeEngine` / `MetalSwapchain` / `MetalMobileSwapchain`) throw `PlatformNotSupportedException` when requested hardware is absent instead of spoofing CPU fallback. GPU hardware tests carry `[Trait("Hardware", "Gpu")]` so CI workflows filter `--filter "Hardware!=Gpu"` cleanly.

---

## 3. Unified 6-Pillar UI Testing Gold Standard

Every Glacier UI application (`Studio`, `SpanCoder`, `Notebook`, `Vision`, `Scrape`, `Remote`, `Showcase`, `Forge`, `Desktop`, `Mobile`) is held to six verification layers:

| Pillar | Standard | Verification Tooling |
| :---: | :--- | :--- |
| **1. Cobertura Coverage** | Measure line and branch coverage per assembly | `dotnet test -c Release --collect:"XPlat Code Coverage"` |
| **2. Unit & Boundary Tests** | Guard every validation rule, store, protocol, and error path | `xUnit` |
| **3. In-Process Headless UI** | Mount Razor components or Avalonia windows without manual clicks | `bunit`, `Avalonia.Headless.XUnit`, or engine headless harnesses |
| **4. Chrome & A11y Audit** | Zero `TODO`/`TBD`/`???`, zero UTF-8 mojibake, zero JS `eval`, zero `#3b82f6` leaks, valid ARIA/Automation labels | Automated `UiChromeAndMojibakeAuditTests` / `UiShellChromeAuditTests` |
| **5. Live Browser / WebView2 E2E** | Real CDP / Chromium session checking `0` console errors, `0` horizontal overflow/clipping at `1280×800` & `1480×940`, `Escape` dismissal, and `110%` zoom containment | `Microsoft.Playwright` (`GLACIER_RUN_E2E=1`) |
| **6. Clean Process & Security** | Kill child process trees in `finally` and scan for secrets | `python scripts/security_check.py <RepoDir>` |

---

## 4. Zero-Secrets Policy

No repository may commit API keys, vault passphrases, tokens, `.env` files, private certificates, or live host credentials. Every repository enforces `.gitignore` secret exclusions and passes `scripts/security_check.py` before commit or publish.
