# Track 4: Desktop UIs, Accessibility & 6-Pillar QA

**Estimated Time:** 4 hours · **Prerequisites:** Blazor or Avalonia fundamentals

---

## Module 1: Glacier Brand System & Help-First UX

1. Adopt the standard Matte Obsidian (`#0f1014`, `#131419`, `#181a20`) and Glacial Cyan (`#06b6d4`, `#22d3ee`) design tokens with `[data-theme="light"]` parity.
2. Embed the 3-facet `GlacierBrandMark` inline SVG crest, `tabular-nums` telemetry HUDs, empty-state onboarding cards, and a searchable `?` / `F1` `HelpDrawer` with `Escape` dismissal.
3. **Checkpoint:** Confirm zero `#3b82f6` Tailwind blue leaks and zero JavaScript `eval` calls.

## Module 2: In-Process Component & Headless Window Testing (`bunit` + `Avalonia.Headless`)

1. Write `bunit` tests for `Photino.Blazor` apps (`Glacier.Studio`, `Glacier.Notebook`, `Glacier.Vision`, `Glacier.Scrape`) covering state updates, presets, themes, and Help drawers.
2. Write `[AvaloniaFact]` headless tests for `Avalonia` apps (`SpanCoder`, `Glacier.Remote`) mounting real windows and dialogs with keyboard navigation checks.
3. **Checkpoint:** Push Cobertura coverage (`--collect:"XPlat Code Coverage"`) above `90%` on authored UI services and components.

## Module 3: Automated Chrome, Mojibake & A11y Audits

1. Implement `UiChromeAndA11yAuditTests` to scan Razor/AXAML/CSS/JS sources and rendered DOM trees for `TODO`/`TBD`/`Placeholder`/`???` and UTF-8 mojibake.
2. Assert semantic landmarks (`main`, `nav[aria-label]`), dialog attributes (`role="dialog"`, `aria-modal="true"`), and explicit labels on interactive controls.
3. **Checkpoint:** Confirm zero audit findings in `-c Release`.

## Module 4: Live Playwright & WebView2 CDP End-to-End Verification

1. Launch the compiled desktop `.exe` with `--remote-debugging-port` and connect `Microsoft.Playwright` via `ConnectOverCDPAsync`.
2. Assert zero console errors, zero uncaught page errors, zero horizontal overflow or clipped toolbar controls across `1280×800` and `1480×940`, and `110%` CSS zoom containment.
3. **Checkpoint:** Stop process trees in `finally` and verify zero orphan processes remain.
