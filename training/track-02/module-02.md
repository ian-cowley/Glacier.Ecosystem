# Track 2 · Module 2: CSR Knowledge Graphs & Token-Budgeted Prompt Packing

**Track:** [Track 2: Enterprise AI, GraphRAG & Agents](../track_02_enterprise_ai_rag.md) · **Module:** 2 of 4 · **Estimated Time:** 75 minutes  
**Packages:** [`Glacier.Graph`](https://github.com/ian-cowley/Glacier.Graph), [`Glacier.Bundle`](https://github.com/ian-cowley/Glacier.Bundle), [`Glacier.Vector`](https://github.com/ian-cowley/Glacier.Vector) (`v2.0.0`)  
**Companion Lab & Samples:** [Lab 05: GraphRAG, Bundle & MemEx](../labs/05_graphrag_and_memex_lab.glnb) · `Glacier.Graph/samples/Glacier.Graph.Demo` · `Glacier.Bundle/samples/Glacier.Bundle.Demo`

---

## 1. Why This Matters

Dense vector search finds passages that share vocabulary with a question, not multi-hop structural dependencies like `ServiceA -> USES -> Cache -> BACKED_BY -> ServiceB`. Meanwhile, gluing raw SQL rows, graph neighbors, vector snippets, and policy text together with `string.Join` is a reliable way to blow past model context limits—or slice a UTF-16 surrogate pair in half and confuse the tokenizer.

`Glacier.Graph` stores topology in flat primitive arrays (`GraphStore`) and sorted Compressed Sparse Row files (`GCSR` v3 via `CsrGraphStore`), `Glacier.Vector 2.0.0` adds `VamanaVectorIndex` (DiskANN), `Int4QuantizedIndex`, filtered `SearchFiltered`, and online `Compact()`, and `Glacier.Bundle` compiles registered `Polaris`, `Vector`, `Graph`, and `DocTree` slices into one strict `TokenBudget` frame with grapheme-safe compaction.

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
flowchart LR
    Mut["GraphStore\n(Forward-Star Arrays + RWLock)"] -->|"CsrGraphCompiler"| Gcsr["GCSR v3 Binary File"]
    Gcsr -->|"useMemoryMapping: true"| Mmf["CsrGraphStore\n(MMF Zero-Copy Spans + OsPagePrefetch)"]
    Mmf -->|"TraversalScratchWorkspace"| Trav["CsrGraphSearch (0 B/op)"]
    Ctx["BundleContext\n(Non-Owning Registry + ConditionalWeakTable)"] --> Comp["CompactingBundleBuilder"]
    Trav --> Ctx
    Comp --> Bud["TokenBudget\n(StrictPrune / HeadTailTruncate / ProportionalDecay)"]
    Bud --> Out["IBufferWriter<char>"]
```

- **Two-Stage Graph Storage (`Glacier.Graph`):** `GraphStore` handles concurrent mutations with `ReaderWriterLockSlim` and snapshots to `GLGR` v2 `.bin` files. Read-heavy workloads compile to `GCSR` v3 where neighbor slices are sorted by `(TargetNodeId, RelationId, Weight)`, allowing zero-copy `MemoryMappedFile` reads and AVX-512/AVX2 `CsrKernels` intersections.
- **Non-Owning Prompt Compiler (`Glacier.Bundle`):** `BundleContext` maps string keys to your existing stores without owning their disposal lifetimes, caches stateless search wrappers via `ConditionalWeakTable`, rents temporary buffers from `ArrayPool<T>.Shared`, and writes formatted prompt frames directly to `IBufferWriter<char>`.

---

## 3. Guided Walkthrough

### Before vs. After: Graph Traversal & Prompt Truncation

Naive object-graph traversal allocates `Node` and `Edge` classes per entity and truncates assembled prompt strings by `.Substring()`, risking mid-word or torn UTF-16 surrogate slices:

```csharp
// Before: per-edge managed objects + naive character slicing
string rawPrompt = sysPrompt + "\n" + graphDump + "\n" + ticketNotes;
if (rawPrompt.Length > 2000) rawPrompt = rawPrompt[..2000]; // May exceed token cap or split surrogate pairs
```

With `Glacier.Graph` and `Glacier.Bundle`, you compile dependencies to `GCSR`, run `0 B/op` Dijkstra over `Span<int>`, and compact sections under an explicit `TokenBudget`:

```csharp
using System;
using System.Buffers;
using Glacier.Bundle.Budgeting;
using Glacier.Bundle.Core;
using Glacier.Graph.Storage;
using Glacier.Graph.Traversal;

// 1. Build Forward-Star graph and compile to sorted GCSR v3
using var graph = new GraphStore(initialNodeCapacity: 1024, initialEdgeCapacity: 4096);
int nodeA = graph.AddNode("ServiceA");
int nodeB = graph.AddNode("ServiceB");
graph.AddEdge("ServiceA", "ServiceB", "DEPENDS_ON", weight: 5.0f);
graph.AddEdge("ServiceA", "Cache", "USES", weight: 0.2f);
graph.AddEdge("Cache", "ServiceB", "BACKED_BY", weight: 0.2f);

CsrGraphCompiler.CompileFromForwardStar(graph, "deps.csr");
using var csr = new CsrGraphStore("deps.csr", useMemoryMapping: true);
var csrSearch = new CsrGraphSearch(csr);

Span<int> pathIds = stackalloc int[32];
int hopNodes = csrSearch.FindShortestPathDijkstra(nodeA, nodeB, pathIds);
Console.WriteLine($"CSR lowest-cost path length: {hopNodes} nodes");

// 2. Register the CSR store in BundleContext and pack inside a 256-token budget
var bundleCtx = new BundleContext();
bundleCtx.RegisterCsrGraphStore("Deps", csr);

var budget = new TokenBudget(totalBudget: 256, defaultStrategy: CompactionStrategy.ProportionalDecay);
budget.Reserve(32); // Reserve room for stop tokens / instructions

var builder = new CompactingBundleBuilder(budget, bundleCtx)
    .BeginBundle("Dependency Brief", priority: int.MaxValue)
    .AddSection("Instructions", priority: 1000, content: "Answer strictly from dependency hops.", isFixed: true)
    .AppendCsrGraphTopology("Topology", priority: 120, csrGraphKey: "Deps", centerNodeId: "ServiceA", maxHops: 2)
    .AddSection("Logs", priority: 20, content: string.Join(" ", Enumerable.Repeat("Cache hit on node Cache.", 30)), strategyOverride: CompactionStrategy.HeadTailTruncate);

var writer = new ArrayBufferWriter<char>();
builder.WriteTo(writer);
Console.WriteLine(writer.WrittenSpan.ToString());
```

### Pairing Filtered Vector Search (`Glacier.Vector 2.0.0`) With `BundleContext`

In `Glacier.Vector 2.0.0`, `VamanaVectorIndex` supports metadata filtering (`SearchFiltered`) and tombstone cleanup (`Delete` + `Compact()`) before passing matched IDs directly into `CompactingBundleBuilder` alongside CSR paths:

```csharp
using Glacier.Vector.Core;
using Glacier.Vector.Index;
using Glacier.Vector.Storage;

using var vecStore = new InMemoryVectorStorage(dimensions: 64);
using var vamana = new VamanaVectorIndex(vecStore, maxDegree: 16, buildBeamWidth: 32);
float[] v0 = new float[64]; v0[0] = 1.0f;
float[] v1 = new float[64]; v1[0] = 0.9f; v1[1] = 0.1f;
int id0 = vamana.Add(v0, "doc0");
int id1 = vamana.Add(v1, "doc1");

// Retract stale document id0 without rebuilding the whole graph
vamana.Delete(id0);
Span<SearchResult> hits = stackalloc SearchResult[2];
int found = vamana.Search(v0, hits, beamWidth: 16);
Console.WriteLine($"Active Vamana hit after tombstone: ID={hits[0].Id}, count={found}");
```

### Run the Sample Demos

```powershell
dotnet run --project Glacier.Graph/samples/Glacier.Graph.Demo/Glacier.Graph.Demo.csproj -c Release
dotnet run --project Glacier.Bundle/samples/Glacier.Bundle.Demo/Glacier.Bundle.Demo.csproj -c Release
```

`Glacier.Graph.Demo` builds a 300,000-node graph, serializes `GLGR` + `GCSR`, and executes BFS/Dijkstra within a bounded 256 KB software LRU cache. `Glacier.Bundle.Demo` compiles a 4-source prompt across tabular, vector, graph, and DocTree slices (`31.64 ms` cold 1-shot; `2.11 us/op` warm `WriteTo` on a 512-token bundle).

---

## 4. Common Pitfalls & Debugging

1. **Passing negative or `NaN` weights into `GraphStore.AddEdge`:** Dijkstra assumes non-negative edge costs, so `GraphStore` rejects negative, `NaN`, or `Infinity` weights. Validate telemetry scores before calling `AddEdge`.
2. **Issuing per-frontier `OsPagePrefetch` calls inside inner BFS loops:** Coarse section prefetches (`csr.PrefetchTopology()` / `csr.PrefetchWeights()` or `prefetchOnOpen: true`) cut cold 500K-node 3-hop latency `5.88x` (`69.23 ms -> 11.78 ms`), whereas per-hop syscall transitions regressed cold and warm queries (`13.8x` slower). Prefetch once before traversal, never per edge.
3. **Disposing `BundleContext` stores mid-build:** `BundleContext` is non-owning. Keep registered `GraphStore`, `CsrGraphStore`, and `HnswVectorIndex` instances alive until after `CompactingBundleBuilder.WriteTo` finishes.
4. **Using character counts instead of `ITokenEstimator` for non-ASCII prompts:** `HeuristicTokenEstimator.TruncateToTokens` aligns cut points to `System.Globalization.StringInfo` grapheme boundaries. Plug in a custom `ITokenEstimator` when matching an exact model BPE tokenizer.

---

## 5. Hands-On Exercise

Build a 4-node service dependency graph in `GraphStore`, compile it to a temporary `.csr` file, register both the `CsrGraphStore` and a `MarkdownTreeParser` runbook inside `BundleContext`, and emit a `180`-token compacted bundle into `ArrayBufferWriter<char>`.

<details>
<summary>Worked Solution</summary>

```csharp
using System;
using System.Buffers;
using System.IO;
using Glacier.Bundle.Budgeting;
using Glacier.Bundle.Core;
using Glacier.DocTree.Core;
using Glacier.Graph.Storage;

string tmpCsr = Path.Combine(Path.GetTempPath(), $"ex_{Guid.NewGuid():N}.csr");
try
{
    using var store = new GraphStore(64, 128);
    store.AddEdge("Gateway", "AuthApi", "CALLS", 1.0f);
    store.AddEdge("AuthApi", "Postgres", "READS", 2.0f);
    store.AddEdge("Gateway", "EdgeCache", "READS", 0.5f);
    CsrGraphCompiler.CompileFromForwardStar(store, tmpCsr);

    using var csr = new CsrGraphStore(tmpCsr, useMemoryMapping: true);
    csr.PrefetchAll();

    DocNode docs = new MarkdownTreeParser().Parse("# Auth SLA\n\n## Token Expiry\nTokens expire after 900 seconds.");

    var ctx = new BundleContext();
    ctx.RegisterCsrGraphStore("Arch", csr);
    ctx.RegisterDocTree("Docs", docs);

    var budget = new TokenBudget(totalBudget: 180, defaultStrategy: CompactionStrategy.ProportionalDecay);
    var writer = new ArrayBufferWriter<char>();

    new CompactingBundleBuilder(budget, ctx)
        .BeginBundle("Auth Incident", priority: int.MaxValue)
        .AddSection("Goal", priority: 500, content: "Trace AuthApi dependencies.", isFixed: true)
        .AppendCsrGraphTopology("Topology", priority: 200, csrGraphKey: "Arch", centerNodeId: "Gateway", maxHops: 2)
        .AppendDocumentTreeSection("SLA", priority: 100, docTreeKey: "Docs", sectionHeader: "Token Expiry")
        .WriteTo(writer);

    Console.WriteLine($"Written chars: {writer.WrittenCount}");
    Console.WriteLine(writer.WrittenSpan.ToString());
}
finally
{
    if (File.Exists(tmpCsr)) File.Delete(tmpCsr);
}
```

</details>

---

## 6. Self-Check

1. **Why does `Glacier.Graph` separate `GraphStore` (`GLGR`) from `CsrGraphStore` (`GCSR`)?**
<details>
<summary>Answer 1</summary>
`GraphStore` supports concurrent dynamic mutations via linked Forward-Star arrays under `ReaderWriterLockSlim`, whereas `CsrGraphCompiler` packs sorted contiguous neighbor slices into read-only `GCSR` images suited for zero-copy `MemoryMappedFile` spans and SIMD `CsrKernels` operations.
</details>

2. **How does `CompactingBundleBuilder` avoid overrunning the target token cap when sections contain multi-byte emojis or CRLF line endings?**
<details>
<summary>Answer 2</summary>
`TokenBudget` reserves header/footer headroom first, applies per-section compaction (`StrictPrune`, `HeadTailTruncate`, `ProportionalDecay`), and truncates along `System.Globalization.StringInfo` text element boundaries so UTF-16 surrogates and `\r\n` pairs never split.
</details>

3. **How does `BundleContext` keep repeated builder calls allocation-lean?**
<details>
<summary>Answer 3</summary>
It caches stateless search wrappers (`GraphSearch`, `CsrGraphSearch`, `TreeSearch`) per store instance in a `ConditionalWeakTable` and rents query scratch buffers from `ArrayPool<T>.Shared`.
</details>

---

**Previous:** [Module 1: Structural Chunking & HNSW Search](module-01.md) · **Track:** [Enterprise AI, GraphRAG & Agents](../track_02_enterprise_ai_rag.md) · **Next:** [Module 3: Episodic Memory & Conformal Routing](module-03.md)
