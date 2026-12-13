# Track 2: Enterprise AI, GraphRAG & Agents

**Estimated Time:** 5 hours · **Prerequisites:** `.NET 10` C# experience

---

## Module 1: Structural Chunking & Dense Vector Search (`Glacier.DocTree` + `Glacier.Vector`)

1. Parse Markdown specifications into a heading-aware AST with `Glacier.DocTree` so code blocks never split mid-fence.
2. Index chunk embeddings inside `Glacier.Vector` using `HNSW` or `IVF-PQ` SIMD distance kernels.
3. **Checkpoint:** Measure sub-millisecond top-K retrieval over 10,000 chunks without an external vector database.

## Module 2: Knowledge Graphs & Token-Budgeted Synthesis (`Glacier.Graph` + `Glacier.Bundle`)

1. Store entity relationships in `Glacier.Graph` Forward Star CSR arrays and map `.gcsr` files straight from disk.
2. Combine `DocTree` sections, `Vector` hits, and 2-hop `Graph` neighborhoods inside `Glacier.Bundle` under a strict 4,096-token budget.
3. **Checkpoint:** Inspect the compiled prompt frame and confirm zero graph-node object allocations during traversal.

## Module 3: Episodic Memory & System-1 Policy Routing (`Glacier.MemEx` + `Glacier.Clavier`)

1. Persist agent turn traces in `Glacier.MemEx` with ACT-R power-law decay and Personalized PageRank activation.
2. Route simple classification (`Choice`) and hypothesis checks (`Noul`) through `Glacier.Clavier` with split conformal escalation thresholds before calling an LLM.
3. **Checkpoint:** Confirm low-confidence inputs escalate cleanly to the full LLM runtime.

## Module 4: Local Serving & Autonomous MCP Agents (`Glacier.Inference` + `Glacier.Serve` + `Glacier.Agent`)

1. Serve a quantized GGUF model via `Glacier.Serve` with PagedAttention KV blocks and continuous batching.
2. Attach an autonomous `Glacier.Agent` tool loop over stdio MCP hosts (`Glacier.Grep`, `Glacier.Sql`, `Glacier.Vector`).
3. **Checkpoint:** Run `Glacier.Shield` (`glacier-pqc`) and `security_check.py` against your service configuration before deployment.
