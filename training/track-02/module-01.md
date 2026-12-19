# Track 2 · Module 1: Structural Markdown Chunking & HNSW Vector Search

**Track:** [Track 2: Enterprise AI, GraphRAG & Agents](../track_02_enterprise_ai_rag.md) · **Module:** 1 of 4 · **Estimated Time:** 75 minutes  
**Packages:** [`Glacier.DocTree`](https://github.com/ian-cowley/Glacier.DocTree), [`Glacier.Vector`](https://github.com/ian-cowley/Glacier.Vector) (`v2.0.0`)  
**Companion Lab & Sample:** [Lab 05: GraphRAG, Bundle & MemEx](../labs/05_graphrag_and_memex_lab.glnb) · `Glacier.Vector/samples/Glacier.Vector.Demo`

---

## 1. Why This Matters

Naive fixed-character text splitters cut Markdown headings away from their paragraphs, slice C# or SQL code fences in half, and strip out section context. Once broken chunks are shipped over JSON/HTTP to a separate vector database process, every query pays serialization overhead, network latency, and managed heap churn.

`Glacier.DocTree` and `Glacier.Vector 2.0.0` fix both layers in-process. `MarkdownTreeParser` builds a heading-aware syntax tree (`DocNode`) that keeps descendant subsections and code blocks intact with breadcrumb provenance, while `HnswVectorIndex`, `VamanaVectorIndex` (DiskANN), `Int4QuantizedIndex` (8x compression), `CsvSvdMipsIndex`, and heterogeneous GPU chunk scans (`Glacier.Gpu 2.0.0` CUDA, AMD ROCm/HIP COv5, Vulkan 1.3, `DualGpu`) query packed SIMD vector chunks directly in `.NET 10` with zero per-query heap allocations.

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
    Md["Raw Markdown Spec"] --> Parse["MarkdownTreeParser / SpanMarkdownParser"]
    Parse --> Ast["DocNode Tree\n(Header1..6, Paragraph, CodeBlock, List)"]
    Ast --> Bread["TreeSearch.GetLlmContextBundle\n(LOCATION Breadcrumb + Subtree)"]
    Bread --> Emb["Embedding Span<float>"]
    Emb --> Store["IVectorStorage\n(InMemory / MMF / Paged)"]
    Store --> Hnsw["Hnsw / Vamana / Int4 / CsvSvd\n(AVX-512, CUDA, HIP COv5, Vulkan)"]
    Hnsw --> Hits["Span<SearchResult> (0 B/query)\n+ SearchFiltered & Compact()"]
```

- **`DocNode` Hierarchy (`Glacier.DocTree`):** Every heading (`Header1`..`Header6`) owns its paragraphs, lists, and code blocks as children, allowing iterative `TreeSearch` walks without call-stack recursion.
- **`IVectorStorage` + `Glacier.Vector 2.0.0` Indexes:** Storage is decoupled from indexing. `InMemoryVectorStorage` stores fixed-size `float[]` chunks, `MmfVectorStorage` maps larger-than-RAM `.bin` files, `HnswVectorIndex.Search` writes top-K matches into a caller's stack buffer (`14.1 us/query`, `0 B/query` on `2k x 128D`), `VamanaVectorIndex` adds DiskANN-style bounded-degree graphs (`40.2 us/q`, `24,860 QPS`, `99.5%` Recall@10, `0 B` Span queries), `Int4QuantizedIndex` delivers 8x compression (`25.2 us/q` `HadamardRotated`, `39,717 QPS`), `SearchFiltered` adapts between bitmask scans (`5.7 us/q` at `2%` selectivity) and inline pre-filtering, `Delete` + `Compact()` reclaims tombstones online (`302.4 ms`), and cached chunk scans (`100k x 1536D`) dispatch across CUDA (`3.06 ms`), Vulkan (`2.80 ms`), and AMD ROCm/HIP (`7.77 ms` on `gfx1150` COv5).

---

## 3. Guided Walkthrough

### Before vs. After: Splitting & Querying Specs

A conventional RAG pipeline slices raw text every 500 characters and allocates a result array on every HTTP vector query:

```csharp
// Before: blind fixed-window slicing breaks code fences and drops section titles
List<string> blindChunks = Enumerable.Range(0, (markdown.Length + 499) / 500)
    .Select(i => markdown.Substring(i * 500, Math.Min(500, markdown.Length - i * 500)))
    .ToList();
// Querying an external vector DB allocates HTTP DTOs and response arrays per search.
```

With `Glacier.DocTree` and `Glacier.Vector`, you parse structure once, preserve full section breadcrumbs, and search in-process on `Span<SearchResult>`:

```csharp
using System;
using Glacier.DocTree.Core;
using Glacier.DocTree.Traversal;
using Glacier.Vector.Core;
using Glacier.Vector.Index;
using Glacier.Vector.Storage;

string spec = """
# Serving Manual

## Rate Limits
Burst ceiling is 1,200 requests per minute per tenant.

```csharp
builder.WithMaxConcurrentConnections(256);
```

## TLS Policy
TLS 1.3 is enabled by default with renegotiation disabled.
""";

// 1. Parse heading hierarchy without breaking the fenced C# snippet
var parser = new MarkdownTreeParser();
DocNode root = parser.Parse(spec);
var treeSearch = new TreeSearch(root);

DocNode? rateSection = treeSearch.FindHeader("Rate Limits");
string breadcrumb = rateSection is not null ? TreeSearch.GetSemanticPath(rateSection) : "Root";
string bundle = treeSearch.GetLlmContextBundle("Rate Limits");
Console.WriteLine($"Breadcrumb: {breadcrumb}");
Console.WriteLine(bundle);

// 2. Index and query embeddings in-process with zero per-query allocations
const int dim = 128;
using var storage = new InMemoryVectorStorage(dimensions: dim);
using var hnsw = new HnswVectorIndex(storage, m: 16, efConstruction: 64);

float[] rateVec = new float[dim];
rateVec[0] = 1.0f;
hnsw.Add(rateVec, "rate-limit");

float[] tlsVec = new float[dim];
tlsVec[1] = 1.0f;
hnsw.Add(tlsVec, "tls");

float[] query = new float[dim];
query[0] = 0.99f;
query[1] = 0.14f;

var topK = new SearchResult[2];
int found = hnsw.Search(query, topK, efSearch: 32);
Console.WriteLine($"Top hit id={topK[0].Id}, score={topK[0].Score:F4} (found={found})");
```

### Run the Companion Vector Demo

```powershell
dotnet run --project Glacier.Vector/samples/Glacier.Vector.Demo/Glacier.Vector.Demo.csproj -c Release -- --headless
```

Expected output summary (CPU path, plus NVIDIA RTX line when CUDA is present):

```text
[1/4] Ingesting 100,000 synthetic normalized embeddings (1536 dimensions)...
[2/4] Single-Query Search Benchmark (Top-5 Nearest Neighbors over 100,000 vectors)...
  -> [CPU AVX-512]       Latency: ... ms (... vectors/sec)
```

---

## 4. Common Pitfalls & Debugging

1. **Sharing `IVectorStorage` across two indexes and disposing one early:** By default, `VectorIndex` and `HnswVectorIndex` dispose the underlying `IVectorStorage` when disposed (`leaveStorageOpen: false`). Pass `leaveStorageOpen: true` on `VectorIndex(storage, leaveStorageOpen: true)` whenever multiple indexes share one storage backend.
2. **Comparing raw unnormalized embeddings under dot-product metrics:** `HnswVectorIndex` cosine scoring expects normalized vectors or consistent scale. Normalize embeddings upfront (or inspect `Glacier.Rag.Embeddings.SimdEmbeddingMath.NormalizeL2InPlace`) before calling `Add` so score thresholds remain predictable.
3. **Allocating a fresh `SearchResult[]` on every query inside tight retrieval loops:** Calling array-returning `Search` allocates a new managed array on every query. Reuse one pre-allocated `var hits = new SearchResult[topK];` buffer across calls via `Search(ReadOnlySpan<float> query, Span<SearchResult> destination, int efSearch)` (note that `SearchResult` contains a `string Metadata` reference, so `stackalloc SearchResult[]` is disallowed by C# `CS0208`).
4. **Assuming `LazyDocNode` keeps relative file paths safe without checks:** When persisting trees with `TreeSerializer.Serialize(root, "./doc_cache")`, node IDs reject path traversal sequences (`/`, `\`, `:`, `..`). Keep cached directory roots isolated per document collection.

---

## 5. Hands-On Exercise

Parse a two-section Markdown runbook using `MarkdownTreeParser`, extract `StructuralPatch` boundaries from a C# snippet using `SimdDocTreePatchChunker`, and verify that `HnswVectorIndex` returns the matching section ID first with `0 B` query allocation.

<details>
<summary>Worked Solution</summary>

```csharp
using System;
using System.Text;
using Glacier.DocTree.Core;
using Glacier.DocTree.Lexer;
using Glacier.DocTree.Traversal;
using Glacier.Vector.Core;
using Glacier.Vector.Index;
using Glacier.Vector.Storage;

string runbook = """
# Storage Runbook

## Checkpoints
Flush dirty Clock-Pro pages before sealing the WAL segment.

## Recovery
Replay CRC-32C records sequentially from the latest valid frame.
""";

DocNode root = new MarkdownTreeParser().Parse(runbook);
string contextBlock = new TreeSearch(root).GetLlmContextBundle("Recovery");

byte[] utf8 = Encoding.UTF8.GetBytes(contextBlock);
int patchCount = SimdDocTreePatchChunker.CountPatches(utf8);
Span<StructuralPatch> patches = stackalloc StructuralPatch[patchCount];
int written = SimdDocTreePatchChunker.ChunkUtf8(utf8, patches);
Console.WriteLine($"Extracted {written} structural patches from Recovery section.");

using var storage = new InMemoryVectorStorage(dimensions: 8);
using var hnsw = new HnswVectorIndex(storage, m: 16, efConstruction: 32);
hnsw.Add(new float[] { 1f, 0f, 0f, 0f, 0f, 0f, 0f, 0f }, "checkpoints");
hnsw.Add(new float[] { 0f, 1f, 0f, 0f, 0f, 0f, 0f, 0f }, "recovery");

var hits = new SearchResult[1];
float[] query = [0.05f, 0.99f, 0f, 0f, 0f, 0f, 0f, 0f];

// Warm JIT before checking allocations
hnsw.Search(query, hits, efSearch: 16);
long before = GC.GetAllocatedBytesForCurrentThread();
int n = hnsw.Search(query, hits, efSearch: 16);
long after = GC.GetAllocatedBytesForCurrentThread();

Console.WriteLine($"Best hit ID={hits[0].Id} (count={n}), allocated={after - before} B");
```

</details>

---

## 6. Self-Check

1. **Why does `MarkdownTreeParser` + `TreeSearch.GetLlmContextBundle` reduce hallucinated answers compared to 500-character sliding windows?**
<details>
<summary>Answer 1</summary>
It preserves parent heading breadcrumbs (`LOCATION: Document Root > ...`) and keeps child paragraphs, lists, and fenced code blocks grouped under their owning section instead of splitting code examples or separating warnings from their headings.
</details>

2. **When should you swap `InMemoryVectorStorage` for `MmfVectorStorage` or `PagedVectorStorage`?**
<details>
<summary>Answer 2</summary>
Use `MmfVectorStorage` when the vector dataset exceeds available RAM and the host supports OS virtual memory mapping; use `PagedVectorStorage(filePath, dimensions, maxMemoryBytes)` when running inside strict memory-capped containers without large mmap headroom.
</details>

3. **How do you query `HnswVectorIndex` without triggering Gen0 collections under high QPS?**
<details>
<summary>Answer 3</summary>
Pass a stack-allocated `Span<SearchResult>` buffer into `hnsw.Search(query, destination, efSearch)` so internal `[ThreadStatic]` bounded heaps handle candidate traversal with `0 B` managed allocations per call.
</details>

---

**Previous:** [Track 2 Overview](../track_02_enterprise_ai_rag.md) · **Track:** [Enterprise AI, GraphRAG & Agents](../track_02_enterprise_ai_rag.md) · **Next:** [Module 2: CSR Knowledge Graphs & Prompt Packing](module-02.md)
