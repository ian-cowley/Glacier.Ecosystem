# Architecture Specification: Glacier Ecosystem
**DMC:** DMC-GLACIER-ECOSYSTEM-040-001  
**Standard:** Arc42 Version 8.2

![Glacier Zero-Copy Fabric](assets/zero_copy_fabric.jpg)

---

## 1. Introduction and Goals

Glacier is an integrated ecosystem of 49 public `.NET 10+` repositories (plus companion workspace operational and verification modules) delivering columnar analytics, relational SQL, scientific computing, computer vision, scraping, vector/graph retrieval, LLM inference, bare-metal GPU compute, and native desktop/web UIs inside one managed process.

| Priority | Quality Goal | Concrete Engineering Target |
| :---: | :--- | :--- |
| **1** | **Zero-Copy In-Process Interop** | Share `Span<T>`, Arrow IPC buffers, CSR arrays, and pinned GPU slabs without JSON, Pickle, or IPC serialization. |
| **2** | **Zero Steady-State Heap Allocation** | Hot compute, tokenization, and pixel kernels allocate `0 B` in steady state (`GC.GetAllocatedBytesForCurrentThread()`). |
| **3** | **Hardware SIMD & Bare-Metal GPU** | Dispatch `Vector512<T>`, `Vector256<T>`, `Vector128<T>`, and direct `CUDA`/`D3D12`/`Vulkan`/`HIP` compute kernels. |
| **4** | **Native AOT & Fast Cold Start** | Core libraries compile cleanly under `<IsAotCompatible>true</IsAotCompatible>` for sub-15 ms CLI and service startup. |
| **5** | **Uniform Quality & Zero Secrets** | Enforce `TreatWarningsAsErrors`, Cobertura coverage gates, automated UI chrome/E2E audits, and secret scans. |

### Stakeholder Matrix

| Stakeholder | Primary Concern | Ecosystem Artifact |
| :--- | :--- | :--- |
| **Python Data Scientists** | Familiar DataFrame, SciPy, CV, and Notebook workflows in C# | [PYTHON_TO_GLACIER.md](PYTHON_TO_GLACIER.md), [training/](training/README.md) |
| **.NET Enterprise Teams** | Running RAG, SQL, and ML directly inside existing `.NET 10` services | [use-cases/](use-cases/README.md), [DECISION_GUIDE.md](DECISION_GUIDE.md) |
| **Systems & GPU Engineers** | Memory ownership, SIMD dispatch, VRAM paging, and zero-GC hot paths | [ARCHITECTURE.md](ARCHITECTURE.md), [STANDARDS_AND_TESTING.md](STANDARDS_AND_TESTING.md) |

---

## 2. Architecture Constraints

1. **Runtime:** 100% `.NET 10` (`net10.0`), `<Nullable>enable</Nullable>`, `<TreatWarningsAsErrors>true</TreatWarningsAsErrors>`, `<AllowUnsafeBlocks>true</AllowUnsafeBlocks>`.
2. **Dependency Discipline:** Tier 0 and Tier 1 foundational engines avoid external native DLL wrappers (`e_sqlite3`, Python runtimes, C++ Torch bindings).
3. **Central Package Management:** Root solutions govern consistent dependency versions across projects without version drift.
4. **Cross-Platform Targets:** Windows 11 x64/ARM64, Linux x64/ARM64, and macOS Apple Silicon (with platform-guarded GPU/windowing backends).

---

## 3. Context and Scope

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
flowchart TD
    Dev["Developer / Data Scientist"] -->|"Interactive C#, SQL, Plots"| NB["Glacier.Notebook / Glacier.Studio / SpanCoder"]
    Web["Web & API Clients"] -->|"HTTP/1.1, OpenAI, KServe v2"| Serve["Glacier.Serve"]
    NB -->|"In-Process Zero-Copy Calls"| Core["Glacier Core Engines\n(Polaris, Sci, ML, Vision, Rag, Inference)"]
    Serve -->|"Continuous Batching"| Core
    Core -->|"Zero-Copy Buffers"| Storage["Local Storage\n(Parquet, Arrow IPC, GGUF, WAL)"]
    Core -->|"Direct Driver / Shaders"| GPU["Physical Hardware\n(AVX-512 CPU, CUDA, D3D12, Vulkan)"]

    style Dev fill:#131419,stroke:#8b93a3,color:#e5e7eb
    style Web fill:#131419,stroke:#8b93a3,color:#e5e7eb
    style NB fill:#181a20,stroke:#f59e0b,color:#e5e7eb
    style Serve fill:#181a20,stroke:#06b6d4,color:#e5e7eb
    style Core fill:#181a20,stroke:#06b6d4,color:#e5e7eb
    style Storage fill:#181a20,stroke:#10b981,color:#e5e7eb
    style GPU fill:#181a20,stroke:#8b5cf6,color:#e5e7eb
```

---

## 4. Solution Strategy

Glacier resolves Python's serialization bottleneck with four structural choices:
- **Strict Dependency Tiering (Tiers 0–4):** Storage, formats, and math primitives sit at Tier 0/1 with zero circular dependencies, allowing higher-level engines (`Rag`, `Inference`, `Notebook`) to share memory directly.
- **Structure-of-Arrays (SoA) & CSR Arenas:** Graphs (`Glacier.Graph`), DOM trees (`Glacier.Scrape`), sparse matrices (`Glacier.Sci`), and DataFrames (`Glacier.Polaris`) store flat primitive arrays instead of pointer-heavy object graphs.
- **Paged Virtualization (`PagedAttention`):** `Glacier.Inference` pages KV-cache memory in fixed token blocks rather than static worst-case VRAM reservations.
- **Direct Hardware Dispatch:** Compute-heavy libraries (`Glacier.Tensor`, `Glacier.Gpu`, `Glacier.Sci`, `Glacier.Vision`) check `Vector512.IsHardwareAccelerated` / `Vector256` / `Vector128` at JIT/AOT time and call GPU compute pipelines directly.

> **Visual Metaphor:** Think of a traditional Python stack as a row of separate workshops across town that mail boxed spreadsheets to each other by courier. Glacier puts every lathe, foundry, inspection bench, and showroom on a single conveyor belt inside one building—every station reads the exact same metal billet without boxing or shipping it.
>
> **Scientific Grounding:**
> 1. Kwon, W., et al. (2023). *Efficient Memory Management for Large Language Model Serving with PagedAttention.* SOSP '23. [https://doi.org/10.1145/3600006.3613165](https://doi.org/10.1145/3600006.3613165)
> 2. Apache Arrow Project. *Apache Arrow Columnar Format Specification.* [https://arrow.apache.org/docs/format/Columnar.html](https://arrow.apache.org/docs/format/Columnar.html)

---

## 5. Building Block View

### Level 2: Five-Tier Dependency Hierarchy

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
flowchart BT
    T0["Tier 0 — Core Formats & Data Primitives\nPolaris · Formats · Storage · Chrono · DocTree · Onnx · RingBuffer"]
    T1["Tier 1 — Indexing, SQL, Crypto & Scraping\nSql · Graph · Vector · Bundle · Codec · Compute · Gpu · Grep · Scrape"]
    T2["Tier 2 — Math, ML, Vision, Autograd & Quantization\nSci · ML · Vision · Tensor · Quant · Tune · Rag · MemEx · Clavier · LittleBit"]
    T3["Tier 3 — Serving, Inference & Distributed Fleets\nInference · Inference.Distributed · Serve · Cluster · Data · Media · Strix · Inkling2"]
    T4["Tier 4 — Desktop Apps, IDEs, CLIs & Tools\nNotebook · Studio · SpanCoder · Showcase · Desktop · Mobile · Plot · StatsViz · Graphics · Forge · Cli · Remote · Shield · Game · tinypdf"]

    T0 --> T1 --> T2 --> T3 --> T4

    style T0 fill:#181a20,stroke:#10b981,color:#e5e7eb
    style T1 fill:#181a20,stroke:#10b981,color:#e5e7eb
    style T2 fill:#181a20,stroke:#06b6d4,color:#e5e7eb
    style T3 fill:#181a20,stroke:#8b5cf6,color:#e5e7eb
    style T4 fill:#181a20,stroke:#f59e0b,color:#e5e7eb
```

---

## 6. Runtime View

### Level 3: Zero-Copy Analytics-to-AI Request Pipeline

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
sequenceDiagram
    participant Src as Glacier.Scrape / Formats
    participant DF as Glacier.Polaris + Sql
    participant Math as Glacier.Sci / ML / Vision
    participant Viz as Glacier.Plot / Notebook
    participant Mem as Glacier.Rag / Inference

    Src->>DF: Emit SoA rows / Arrow IPC spans
    DF->>Math: Pass contiguous column ReadOnlySpan<double>
    Math->>Viz: Decimate LTTB / render SVG & PNG framebuffers
    DF->>Mem: Pack budgeted context via Glacier.Bundle
    Mem-->>Viz: Stream generated tokens & structured tables
```

---

## 7. Deployment View

| Deployment Profile | Target Components | Distribution Form |
| :--- | :--- | :--- |
| **Library NuGet Consumption** | Tier 0–3 engines (`Polaris`, `Sci`, `Vision`, `Scrape`, `Tensor`, `Rag`) | NuGet packages (`PackageReference` / local `ProjectReference`) |
| **Serverless / Edge CLI** | `Glacier.Cli`, `Glacier.Scrape.Cli`, `Glacier.Shield`, `Glacier.Forge` | Native AOT single-file binary (`40–120 MB`, `<15 ms` startup) |
| **Desktop Workbenches** | `Glacier.Notebook`, `Glacier.Studio`, `SpanCoder`, `Glacier.Vision`, `Glacier.Scrape`, `Glacier.Remote` | `Photino.Blazor` (`WebView2`) or `Avalonia 11` desktop binaries |
| **Distributed GPU Fleet** | `Glacier.Serve`, `Glacier.Cluster`, `Glacier.Inference.Distributed`, `Glacier.Strix` | Coordinator + Worker nodes over binary `System.IO.Pipelines` framing |

---

## 8. Cross-Cutting Concepts

### Level 4: Memory Ownership & Hot-Path Contract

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
classDiagram
    direction TB
    class HotPathBufferContract {
        +ReadOnlySpan~byte~ InputBytes : Stack-only slice
        +Span~double~ ScratchArena : Pooled via ArrayPool
        +NativeMemoryBlock PinnedSlab : Unmanaged aligned 64B
        +Vector512~double~ SimdLane : 8x float64 per instruction
        -- Invariant: 0 B managed heap alloc in steady state --
    }
```

- **Zero-Allocation Hot Paths:** Core loops accept caller-owned `Span<T>` / `ArrayPool<T>` scratch buffers rather than allocating output arrays per call.
- **UI Brand & Accessibility Contract:** Desktop apps share Matte Obsidian (`#0f1014`) + Glacial Cyan (`#06b6d4`), Dark/Light theme switching, 3-facet `GlacierBrandMark`, `tabular-nums` telemetry, and searchable `?`/`F1` Help Drawers.

---

## 9. Architecture Decisions (ADRs)

| ADR | Decision | Rationale |
| :--- | :--- | :--- |
| **ADR-001** | Build pure C# Tier 0–2 engines instead of wrapping Python/C++ DLLs | Eliminates marshaling overhead, GIL contention, and multi-GB container bloat. |
| **ADR-002** | Standardize on `Photino.Blazor` and `Avalonia` for desktop tools | Preserves native `.NET 10` process hosting with fast startup and `bunit`/`Avalonia.Headless` testability. |
| **ADR-003** | Enforce `ManagePackageVersionsCentrally` + conditional local `ProjectReference` | Lets developers build standalone NuGet packages or full-solution local source trees without friction. |
| **ADR-004** | Require `GLACIER-STD-DOCS-001` + `security_check.py` across every repo | Prevents documentation drift and blocks credential leaks before commit or publish. |

---

## 10. Quality Requirements

- **Correctness & Numerical Parity:** Every math, ML, and CV kernel verifies analytical or golden-file parity (`Glacier.Polaris` 135/135 golden tests; `Glacier.Sci` vs analytical solutions).
- **Allocation Verification:** Performance-critical APIs assert `0 B` via `GC.GetAllocatedBytesForCurrentThread()`.
- **UI Quality Gate:** Every UI app maintains automated `bunit`/`Avalonia.Headless` coverage, zero mojibake/placeholder chrome audits, and multi-viewport live Playwright/WebView2 E2E validation.

---

## 11. Risks and Technical Debt

- **Windows/Linux Driver Parity:** Bare-metal `Direct3D 12`, `CUDA`, and `Vulkan` paths vary by host hardware; CPU `Vector512`/`Vector256` scalar fallbacks stay active everywhere.
- **Offline Multi-Repo NuGet Graph:** Standalone builds resolve peer Glacier packages from GitHub Packages or local sibling checkouts via `UseLocalProjectReferences`.

---

## 12. Glossary

- **Native AOT:** Ahead-of-time compilation producing self-contained native machine executables without a JIT runtime.
- **CSR (Compressed Sparse Row):** Flat array representation for sparse matrices and graphs storing row offsets, column indices, and edge weights contiguously.
- **SoA (Structure of Arrays):** Memory layout grouping fields by column instead of per-object heap instances for cache locality and SIMD execution.
- **PagedAttention:** Virtualized block allocator managing LLM key-value caches in small fixed token pages instead of contiguous pre-allocations.
