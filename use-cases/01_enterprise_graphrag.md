# Use Case 01: Enterprise GraphRAG & Agentic Memory

**Packages:** `Glacier.DocTree`, `Glacier.Vector`, `Glacier.Graph`, `Glacier.MemEx`, `Glacier.Bundle`, `Glacier.Rag`, `Glacier.Inference`, `Glacier.Serve`, `Glacier.Agent`

## Problem Solved

Python RAG stacks scatter documents across LangChain, ChromaDB, Neo4j, and an external vLLM server, adding network serialization latency at every hop. Glacier runs structural parsing, HNSW vector search, CSR graph traversal, episodic memory, and LLM decoding inside one address space.

## Architecture Flow

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'darkMode': true }}}%%
flowchart LR
    Docs["Markdown & Code\nGlacier.DocTree"] -->|"Semantic Chunks"| Vec["Dense Index\nGlacier.Vector (HNSW)"]
    Docs -->|"Entity Triples"| Graph["CSR Graph\nGlacier.Graph"]
    Mem["Episodic Traces\nGlacier.MemEx"] --> Bundle["Prompt Compiler\nGlacier.Bundle"]
    Vec --> Bundle
    Graph --> Bundle
    Bundle -->|"Budgeted Context"| Inf["Local LLM Runtime\nGlacier.Inference"]
    Inf --> Serve["OpenAI / HTTP API\nGlacier.Serve"]
    Agent["Tool Loop\nGlacier.Agent"] <--> Serve

    style Docs fill:#238636,stroke:#3fb950,color:#ffffff
    style Vec fill:#1f6feb,stroke:#58a6ff,color:#ffffff
    style Graph fill:#1f6feb,stroke:#58a6ff,color:#ffffff
    style Mem fill:#1f6feb,stroke:#58a6ff,color:#ffffff
    style Bundle fill:#1f6feb,stroke:#58a6ff,color:#ffffff
    style Inf fill:#8957e5,stroke:#bc8cff,color:#ffffff
    style Serve fill:#238636,stroke:#3fb950,color:#ffffff
    style Agent fill:#30363d,stroke:#8b949e,color:#ffffff
```

## Integration Sequence

1. Parse repository docs and specs with `Glacier.DocTree` so headings and code blocks stay intact.
2. Index chunk embeddings into `Glacier.Vector` (`HNSW` / `IVF-PQ`) and entity links into `Glacier.Graph` (`CSR`).
3. Record tool outcomes in `Glacier.MemEx` with ACT-R temporal decay.
4. Pack top-ranked chunks, 2-hop subgraphs, and episodic context under a hard token limit via `Glacier.Bundle`.
5. Stream completions from `Glacier.Inference` or expose an OpenAI-compatible endpoint via `Glacier.Serve`.

## Minimal C# Blueprint

```csharp
using Glacier.Bundle;
using Glacier.DocTree;

var tree = MarkdownDocumentTree.Parse(markdownText);
var bundle = new BundleContext(tokenBudget: 4096)
    .AddDocTree("architecture", tree)
    .CompilePrompt(query: "How does PagedAttention allocate KV blocks?");
```
