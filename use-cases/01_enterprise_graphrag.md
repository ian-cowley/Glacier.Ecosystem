# Use Case 01: Enterprise GraphRAG & Agentic Memory

![Enterprise GraphRAG Architecture](assets/uc01_graphrag.jpg)

**Packages:** [`Glacier.Pdf`](https://github.com/ian-cowley/Glacier.Pdf), [`Glacier.DocTree`](https://github.com/ian-cowley/Glacier.DocTree), [`Glacier.Vector`](https://github.com/ian-cowley/Glacier.Vector), [`Glacier.Graph`](https://github.com/ian-cowley/Glacier.Graph), [`Glacier.MemEx`](https://github.com/ian-cowley/Glacier.MemEx), [`Glacier.Bundle`](https://github.com/ian-cowley/Glacier.Bundle), [`Glacier.Rag`](https://github.com/ian-cowley/Glacier.Rag), [`Glacier.Inference`](https://github.com/ian-cowley/Glacier.Inference), [`Glacier.Serve`](https://github.com/ian-cowley/Glacier.Serve), [`Glacier.Agent`](https://github.com/ian-cowley/Glacier.Agent)

## Problem Solved

Python RAG stacks scatter documents across LangChain, ChromaDB, Neo4j, and an external vLLM server, adding network serialization latency at every hop. Glacier runs structural parsing, HNSW vector search, CSR graph traversal, episodic memory, and LLM decoding inside one address space.

## Architecture Flow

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
    Docs["Markdown & Code\nGlacier.DocTree"] -->|"Semantic Chunks"| Vec["Dense & Quantized Index\nGlacier.Vector 2.0 (HNSW / Vamana / Int4)"]
    Docs -->|"Entity Triples"| Graph["CSR Graph\nGlacier.Graph"]
    Mem["Episodic Traces\nGlacier.MemEx"] --> Bundle["Prompt Compiler\nGlacier.Bundle"]
    Vec --> Bundle
    Graph --> Bundle
    Bundle -->|"Budgeted Context"| Inf["Local LLM Runtime\nGlacier.Inference"]
    Inf --> Serve["OpenAI / HTTP API\nGlacier.Serve"]
    Agent["Tool Loop\nGlacier.Agent"] <--> Serve

    style Docs fill:#181a20,stroke:#10b981,color:#e5e7eb
    style Vec fill:#181a20,stroke:#06b6d4,color:#e5e7eb
    style Graph fill:#181a20,stroke:#06b6d4,color:#e5e7eb
    style Mem fill:#181a20,stroke:#06b6d4,color:#e5e7eb
    style Bundle fill:#181a20,stroke:#06b6d4,color:#e5e7eb
    style Inf fill:#181a20,stroke:#8b5cf6,color:#e5e7eb
    style Serve fill:#181a20,stroke:#06b6d4,color:#e5e7eb
    style Agent fill:#131419,stroke:#8b93a3,color:#e5e7eb
```

## Integration Sequence

1. Extract clean text from source PDFs and HTML with `Glacier.Pdf`, then parse repository docs and specs with `Glacier.DocTree` so headings and code blocks stay intact.
2. Index chunk embeddings into `Glacier.Vector` (`v2.0.0`: `HnswVectorIndex`, `VamanaVectorIndex`, `Int4QuantizedIndex`, or exact `CsvSvdMipsIndex` with `SearchFiltered` and CUDA/ROCm HIP/Vulkan scans) and entity links into `Glacier.Graph` (`GCSR`).
3. Record tool outcomes in `Glacier.MemEx` with ACT-R temporal decay.
4. Pack top-ranked chunks, 2-hop subgraphs, and episodic context under a hard token limit via `Glacier.Bundle`.
5. Stream completions from `Glacier.Inference` or expose an OpenAI-compatible endpoint via `Glacier.Serve`.

## Minimal C# Blueprint

```csharp
using Glacier.Bundle.Budgeting;
using Glacier.Bundle.Core;
using Glacier.DocTree.Core;

var tree = new MarkdownTreeParser().Parse(markdownText);
var context = new BundleContext();
context.RegisterDocTree("architecture", tree);

var budget = new TokenBudget(totalBudget: 4096, defaultStrategy: CompactionStrategy.ProportionalDecay);
var builder = new CompactingBundleBuilder(budget, context)
    .BeginBundle("Architecture Query", priority: int.MaxValue)
    .AppendDocumentTreeSection("architecture", "PagedAttention");
```

Continue with [Track 2: Enterprise AI & GraphRAG](../training/track_02_enterprise_ai_rag.md) and [Lab 05](../training/labs/05_graphrag_and_memex_lab.glnb).
