# Track 2: Enterprise AI, GraphRAG & Agents

![Track 2: Enterprise AI & GraphRAG](assets/track02_graphrag.jpg)

**Estimated Time:** 5 hours · **Format:** 4 Hands-On Modules + Guided `.glnb` Labs

Track 2 teaches you how to replace external vector databases, graph stores, Python RAG orchestrators, and HTTP agent wrappers with pure C# `.NET 10` libraries running inside one zero-copy process address space. You start from raw Markdown documents and finish with a PagedAttention serving endpoint wired to a Native AOT MCP agent loop and episodic memory.

---

## Prerequisites

- Working `.NET 10` SDK (`net10.0`) and familiarity with `Span<T>`, `IDisposable`, and `async`/`await`
- Completion of [Track 1: Python to Glacier](track_01_python_to_glacier.md) or basic comfort with `Glacier.Polaris` tables
- Optional local `.gguf` model if running Module 4 live LLM serving against [`Glacier.Inference`](https://github.com/ian-cowley/Glacier.Inference) (every module exercise runs offline without GPU hardware or API keys)

---

## Architecture Map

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
    M1["Module 1\nGlacier.DocTree + Glacier.Vector"] --> M2["Module 2\nGlacier.Graph + Glacier.Bundle"]
    M2 --> M3["Module 3\nGlacier.MemEx + Glacier.Clavier"]
    M3 --> M4["Module 4\nGlacier.Serve + Glacier.Rag + Glacier.Agent"]
```

---

## Curriculum Modules

| Module | Topic & Core Packages | Runnable Lab & Demos | Time |
| :--- | :--- | :--- | :---: |
| **[Module 1: Structural Chunking & Vector Search](track-02/module-01.md)** | Parse heading trees (`Glacier.DocTree`), run zero-alloc `HnswVectorIndex`, `VamanaVectorIndex`, `Int4QuantizedIndex`, and GPU scans (`Glacier.Vector 2.0`) | [Lab 05](labs/05_graphrag_and_memex_lab.glnb) · `Glacier.Vector.Demo` | 75 min |
| **[Module 2: CSR Knowledge Graphs & Prompt Packing](track-02/module-02.md)** | Compile Forward-Star graphs to `.gcsr` (`Glacier.Graph`) and enforce hard token limits (`Glacier.Bundle`) | [Lab 05](labs/05_graphrag_and_memex_lab.glnb) · `Glacier.Graph.Demo` · `Glacier.Bundle.Demo` | 75 min |
| **[Module 3: Episodic Memory & Conformal Routing](track-02/module-03.md)** | Score traces with ACT-R decay + PPR (`Glacier.MemEx`) and gate System-1 actions (`Glacier.Clavier`) | [Lab 05](labs/05_graphrag_and_memex_lab.glnb) · `Glacier.MemEx.Demo` · `Glacier.Clavier.Demo` | 75 min |
| **[Module 4: PagedAttention Serving & MCP Agents](track-02/module-04.md)** | Serve endpoints (`Glacier.Serve`), run hybrid GraphRAG (`Glacier.Rag`), and connect MCP tools (`Glacier.Agent`) | [Lab 08](labs/08_inference_and_serve_lab.glnb) · `Glacier.Serve.Demo` · `Glacier.Rag.Demo` · `Glacier.Agent.Demo` | 75 min |

---

## Package Roles Across Track 2

| Package | Primary Responsibility | Key Types Covered |
| :--- | :--- | :--- |
| **`Glacier.DocTree`** | Heading-aware Markdown AST & byte-patch lexing | `MarkdownTreeParser`, `TreeSearch`, `SimdDocTreePatchChunker` |
| **`Glacier.Vector` (`v2.0.0`)** | Embedded SIMD & CUDA/ROCm HIP/Vulkan similarity indexing | `InMemoryVectorStorage`, `MmfVectorStorage`, `HnswVectorIndex`, `VamanaVectorIndex`, `Int4QuantizedIndex`, `SearchFiltered` |
| **`Glacier.Graph`** | Mutable Forward-Star & static `.gcsr` graphs | `GraphStore`, `CsrGraphCompiler`, `CsrGraphStore`, `CsrGraphSearch` |
| **`Glacier.Bundle`** | Token-budgeted multi-store prompt assembly | `BundleContext`, `TokenBudget`, `CompactingBundleBuilder` |
| **`Glacier.MemEx`** | ACT-R episodic memory & KV-preserving Gateway | `MemExEngine`, `EpisodicTrace`, `StreamingToolCallSanitizer` |
| **`Glacier.Clavier`** | Sub-millisecond System-1 heads & conformal gating | `ClavierSession`, `ClavierDecision`, `ClavierNoul`, `ClavierScore` |
| **`Glacier.Serve`** | Native AOT HTTP/1.1 & PagedAttention server | `GlacierServeApp`, `ModelRegistry`, `PagedBlockPool`, `ContinuousBatchEngine` |
| **`Glacier.Rag`** | Unified HNSW + CSR HippoRAG + prompt escaping | `GraphRagEngine`, `FastHashEmbeddingModel`, `PromptSanitizer` |
| **`Glacier.Agent`** | Zero-reflection MCP loops & OS process sandboxing | `AgentExecutionEngine`, `McpServer`, `McpClient`, `OsProcessSandbox` |

---

## How to Work Through This Track

1. **Read the module walkthrough first:** Each lesson compares conventional multi-service Python/HTTP patterns against in-process `.NET 10` memory layouts and names exact failure modes (such as `0 B` heap traps, fence splitting, or prefix-cache busting).
2. **Run the companion demos offline:** Every repository sample runs with `dotnet run --project <Repo>/samples/<Repo>.Demo/<Repo>.Demo.csproj -c Release` without external API keys.
3. **Complete the exercise and self-check:** Write your solution before opening the collapsed `<details>` reference, then verify the multi-package pipeline inside [`Glacier.Notebook`](https://github.com/ian-cowley/Glacier.Notebook) using [Lab 05](labs/05_graphrag_and_memex_lab.glnb) and [Lab 08](labs/08_inference_and_serve_lab.glnb).

---

## Verification Checklist

Before advancing to Track 3, verify you can run all four milestones locally:

- Measure `0 B` steady-state query allocations on `HnswVectorIndex.Search` using a stack-allocated `Span<SearchResult>`.
- Compile a `GraphStore` to `.gcsr`, memory-map it with `CsrGraphStore`, and emit a `CompactingBundleBuilder` frame under `TokenBudget`.
- Query `MemExEngine` in offline `FastHashEmbeddingModel` mode and calibrate `ClavierSession.DecideConformalSet` for `alpha = 0.05f`.
- Connect `McpServer` and `McpClient` over `InMemoryMcpTransport` to expose `GraphRagEngine` retrieval without reflection.

---

## Companion Reference Guides

- [Use Case 01: Enterprise GraphRAG](../use-cases/01_enterprise_graphrag.md) — End-to-end architecture combining `DocTree`, `Vector`, `Graph`, `Bundle`, `Rag`, and `Serve`
- [MCP Setup: `Glacier.Vector`](https://github.com/ian-cowley/Glacier.Vector/blob/main/docs/mcp.md) · [`Glacier.Graph`](https://github.com/ian-cowley/Glacier.Graph/blob/main/docs/mcp.md) · [`Glacier.Agent`](https://github.com/ian-cowley/Glacier.Agent/blob/main/docs/mcp.md) · [`Glacier.MemEx`](https://github.com/ian-cowley/Glacier.MemEx/blob/main/docs/mcp.md)
- [Package Decision Guide](../DECISION_GUIDE.md) — When to pick `Glacier.Rag` vs. composing `DocTree` + `Vector` + `Graph` + `Bundle` directly

---

**Start here:** [Module 1: Structural Markdown Chunking & HNSW Vector Search](track-02/module-01.md) · **Next Track:** [Track 3: Zero-Alloc & GPU Systems](track_03_zero_alloc_gpu.md)
