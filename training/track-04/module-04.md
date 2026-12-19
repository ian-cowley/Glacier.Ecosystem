[Track 4: Desktop UIs, Accessibility & 6-Pillar QA](../track_04_glacier_uis_testing.md) · **Module 4 of 4**

# Module 4: Live Playwright CDP E2E, Span Cryptography & PQC Readiness

- **Estimated Time:** 60 minutes
- **Packages & Repositories:** [`Glacier.Studio`](https://github.com/ian-cowley/Glacier.Studio), [`Glacier.Notebook`](https://github.com/ian-cowley/Glacier.Notebook) (`v2.0.0`), [`Glacier.Codec`](https://github.com/ian-cowley/Glacier.Codec), [`Glacier.Shield`](https://github.com/ian-cowley/Glacier.Shield)
- **Companion Lab & Reference:** [Lab 10: Glacier.Codec Crypto & Glacier.Shield PQC Audit](../labs/10_codec_and_shield_lab.glnb) · [Use Case 06: Secure Edge & Remote](../../use-cases/06_secure_edge_and_remote.md)

---

## 1. Why This Matters

In-process `bunit` tests prove that Razor templates emit valid markup, yet they cannot catch WebView2 layout clipping, CSS zoom overflow at `110%`, slow IPC hangs, or zombie `msedgewebview2.exe` processes left behind holding locks on `bin/` after a test crash. At the same time, desktop shells store API keys locally and open network sockets that require fast span-level cryptography and regular Post-Quantum Cryptography (PQC) audits.

Pillars 5 and 6 of Glacier's QA standard close the loop: live `Microsoft.Playwright` sessions attach to the compiled desktop executable over Chromium DevTools Protocol (`ConnectOverCDPAsync`), verify responsive containment and `finally` process-tree cleanup across `Studio`, `Notebook 2.0.0`, `Vision 2.0.0`, and `Scrape 2.0.0`, and pair with `Glacier.Codec` span AEAD/PQC primitives and `Glacier.Shield` read-only security scans.

---

## 2. Mental Model & Architecture

The E2E harness launches the real Photino binary with an ephemeral `--remote-debugging-port` and isolated user profile, inspects real DOM bounding rectangles across viewports, and tears down the entire process tree in `finally`.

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
    Runner["E2E Test (GLACIER_RUN_E2E=1)\nGetFreeTcpPort() + temp userDataDir"] -->|WEBVIEW2_ADDITIONAL_BROWSER_ARGUMENTS| App["Compiled Desktop .exe\n--remote-debugging-port=PORT"]
    App -->|WaitForCdpReadyAsync /json/version| CDP["Playwright ConnectOverCDPAsync"]
    CDP --> Checks["Viewports: 1280x800, 1480x940, 1080x720\n110% Zoom Containment + Escape + <4s Tab Switch"]
    Checks --> Finally["finally: proc.Kill(entireProcessTree: true)\n+ restore NO_PROXY + delete temp dir"]
    Sec["Security Gate\nGlacier.Codec + Glacier.Shield + security_check.py"] --> Ship["Clean Release Candidate"]
    Finally --> Ship
```

---

## 3. Guided Walkthrough

### Live Playwright WebView2 CDP Verification

**Before (launching Playwright against a mock server):** browser-only tests miss WebView2 user-data lock contention, corporate proxy interception of `localhost`, and native window framing offsets.

**After (`GlacierStudioWebViewE2ETests.cs`):**

1. **Opt-in gate & ephemeral isolation:** Tests exit early unless `GLACIER_RUN_E2E=1`, bind an ephemeral port via `TcpListener(IPAddress.Loopback, 0)`, allocate a unique `WEBVIEW2_USER_DATA_FOLDER`, and set `NO_PROXY=localhost,127.0.0.1` so HTTP probes to `/json/version` never route through system proxies.
2. **Layout & `110%` zoom containment:** After connecting via `playwright.Chromium.ConnectOverCDPAsync(...)`, the test scales zoom to `110%`, verifies `.gs-container` and `.gs-sidebar-footer` fit inside `window.innerWidth` and `window.innerHeight`, resets zoom to `100%`, presses `Escape` to dismiss the Settings modal, and checks `scrollWidth <= innerWidth` across `1480x940` and `1080x720`.
3. **Strict `finally` cleanup:** Always restore `NO_PROXY`, kill `proc.Kill(entireProcessTree: true)` if still alive, and delete `userDataDir`.

```powershell
# Run Playwright WebView2 E2E after building Release
dotnet build Glacier.Studio/src/Glacier.Studio/Glacier.Studio.csproj -c Release -p:NuGetAudit=false
$env:GLACIER_RUN_E2E = "1"
dotnet test Glacier.Studio/tests/Glacier.Studio.Tests/Glacier.Studio.Tests.csproj -c Release -p:NuGetAudit=false --filter "Category=E2E"
dotnet test Glacier.Notebook/tests/Glacier.Notebook.Tests/Glacier.Notebook.Tests.csproj -c Release -p:NuGetAudit=false --filter "Category=E2E"
```

### Span Cryptography (`Glacier.Codec`) & Read-Only PQC Audits (`Glacier.Shield`)

Desktop shells (`Glacier.Studio` with `"GST\x03"`, `SpanCoder` with `"SPN\x03"`) and transport channels rely on zero-allocation `Span<byte>` crypto. In [Lab 10](../labs/10_codec_and_shield_lab.glnb), `Glacier.Codec` encrypts, hashes, compresses, and generates a hybrid post-quantum keypair (`MlKem1024Hqc256`) directly on stack buffers, while `Glacier.Shield` runs a strictly read-only configuration scan (`ShieldScanner.Scan`):

```csharp
// Excerpt from Glacier.Ecosystem/training/labs/10_codec_and_shield_lab.glnb
ReadOnlySpan<byte> payload = "Glacier span-level security payload"u8;
Span<byte> cipher = stackalloc byte[payload.Length];
Span<byte> tag = stackalloc byte[16];
Aes256Gcm.Encrypt(key, nonce, payload, cipher, tag);

using KemKeyPair pqcPair = KemFactory.CreateKeyPair(KemAlgorithm.MlKem1024Hqc256);
ScanReport report = ShieldScanner.Scan([tempDir], new ScanOptions { DiscoverSystemDefaults = false });
Console.WriteLine($"Scanned {report.Summary.FilesScanned} files: P0={report.Summary.P0Count}, PQC={report.Summary.HybridOrPqcCount}");
```

Pair code-level PQC checks with the repository secrets gate before every commit:

```powershell
python scripts/security_check.py Glacier.Studio
```

Expected output:

```text
[SECURITY] Running Glacier Secrets Scanner on: ...\Glacier.Studio
  Scanned 80 files.
  [PASSED] Zero secrets or credentials detected. Safe to commit/publish.
```

---

## 4. Common Pitfalls & Debugging

1. **Calling `proc.Kill()` without `entireProcessTree: true`:** Killing only the parent `.exe` leaves child `msedgewebview2.exe` processes holding file locks on `userDataDir` and `bin/`. Always pass `entireProcessTree: true`.
2. **CDP connection timeout when a system HTTP proxy is active:** `HttpClient` checking `http://localhost:<port>/json/version` routes through corporate proxies unless `NO_PROXY=localhost,127.0.0.1` (plus `UseProxy = false` on `HttpClientHandler`) is set.
3. **Leaving `GLACIER_RUN_E2E=1` unset when running `Category=E2E`:** Tests return immediately with `0` assertions executed so headless CI without WebView2 stays green. Confirm test duration and screenshot output when running locally.
4. **Running `ShieldScanner.Scan` with `DiscoverSystemDefaults = true` inside unit tests:** Discovering host OS `/etc/ssh` or user `~/.ssh` files mixes machine state into deterministic tests. Set `DiscoverSystemDefaults = false` and scan an isolated temp directory.

---

## 5. Hands-On Exercise

Open [Lab 10](../labs/10_codec_and_shield_lab.glnb) and inspect Cells 1 and 2. Then write a small C# helper `VerifyAndAuditConfig(string configDir, ReadOnlySpan<byte> key, ReadOnlySpan<byte> nonce, ReadOnlySpan<byte> plaintext)` that:

1. Encrypts `plaintext` with `Aes256Gcm.Encrypt` and decrypts it back, throwing `CryptographicException` if `Aes256Gcm.Decrypt` returns `false`.
2. Hashes `plaintext` into a 32-byte stack buffer with `Blake3Hasher.Hash`.
3. Runs `ShieldScanner.Scan([configDir], new ScanOptions { DiscoverSystemDefaults = false })` and returns `report.Summary.P0Count == 0`.

<details>
<summary>Worked Solution</summary>

```csharp
using System;
using System.Security.Cryptography;
using Glacier.Codec.Cryptography.AesGcm;
using Glacier.Codec.Hashing.Blake3;
using Glacier.Shield.Core.Models;
using Glacier.Shield.Core.Scanning;

public static class ReleaseSecurityGate
{
    public static bool VerifyAndAuditConfig(
        string configDir,
        ReadOnlySpan<byte> key,
        ReadOnlySpan<byte> nonce,
        ReadOnlySpan<byte> plaintext)
    {
        Span<byte> cipher = stackalloc byte[plaintext.Length];
        Span<byte> tag = stackalloc byte[16];
        Span<byte> roundTrip = stackalloc byte[plaintext.Length];

        Aes256Gcm.Encrypt(key, nonce, plaintext, cipher, tag);
        if (!Aes256Gcm.Decrypt(key, nonce, cipher, tag, roundTrip))
            throw new CryptographicException("AEAD authentication tag mismatch.");

        Span<byte> blake3 = stackalloc byte[32];
        Blake3Hasher.Hash(plaintext, blake3);

        ScanReport report = ShieldScanner.Scan(
            [configDir],
            new ScanOptions { DiscoverSystemDefaults = false });

        return report.Summary.P0Count == 0;
    }
}
```

</details>

---

## 6. Self-Check

1. **Why do WebView2 E2E tests pass `WEBVIEW2_USER_DATA_FOLDER` pointing to a fresh temp GUID directory?**
   <details>
   <summary>Answer</summary>
   An isolated `userDataDir` prevents WebView2 profile locks from colliding with an already open desktop session and avoids leaking saved cookies or workspace preferences across test runs.
   </details>

2. **What three layout regressions does `GlacierStudioWebViewE2ETests` guard against across `1080x720`, `1280x800`, and `1480x940`?**
   <details>
   <summary>Answer</summary>
   Horizontal document overflow (`scrollWidth > innerWidth`), clipped or crushed chat header titles/controls, and sidebar footer overflow at `110%` CSS zoom.
   </details>

3. **Why is `Glacier.Shield` paired with `scripts/security_check.py` instead of replacing it?**
   <details>
   <summary>Answer</summary>
   `Glacier.Shield` audits TLS/SSH/cipher posture and PQC readiness across configs and hosts, whereas `scripts/security_check.py` scans source files for committed API keys, tokens, vault files, and private credentials before `git commit` or package publish.
   </details>

---

[Previous: Module 3 — Automated Chrome, Mojibake & Accessibility Audits](module-03.md) · [Track 4 Overview](../track_04_glacier_uis_testing.md) · [Next: Track 4 Hub](../track_04_glacier_uis_testing.md)
