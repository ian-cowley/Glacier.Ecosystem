# Track 2 · Module 4: PagedAttention Serving & Autonomous MCP Agents

**Track:** [Track 2: Enterprise AI, GraphRAG & Agents](../track_02_enterprise_ai_rag.md) · **Module:** 4 of 4 · **Estimated Time:** 75 minutes  
**Packages:** [`Glacier.Serve`](https://github.com/ian-cowley/Glacier.Serve), [`Glacier.Rag`](https://github.com/ian-cowley/Glacier.Rag), [`Glacier.Agent`](https://github.com/ian-cowley/Glacier.Agent), [`Glacier.Onnx`](https://github.com/ian-cowley/Glacier.Onnx) (`v2.0.0`)  
**Companion Lab & Samples:** [Lab 08: PagedAttention & Serve](../labs/08_inference_and_serve_lab.glnb) · `Glacier.Serve.Demo` · `Glacier.Rag.Demo` · `Glacier.Agent.Demo`

---

## 1. Why This Matters

Production AI systems often split into three fragile tiers: a Python web server proxying requests, a separate RAG microservice querying external databases, and an agent wrapper spawning unconstrained shell commands. Crossing process boundaries on every tool call adds latency, complicates auth, and gives security reviewers gray hair.

`Glacier.Serve`, `Glacier.Rag`, `Glacier.Agent`, and `Glacier.Onnx 2.0.0` collapse that stack into Native AOT `.NET 10` libraries. `Glacier.Serve` hosts OpenAI, Ollama, TF Serving v1, and KServe v2 REST/gRPC routes directly over sockets with 16-token `PagedBlockPool` KV management (and serves compiled `Glacier.Onnx 2.0.0` `GraphSession` models inside `ModelRegistry`); `Glacier.Rag` runs hybrid vector + CSR GraphRAG retrieval with prompt-injection escaping; and `Glacier.Agent` executes multi-step tool loops over zero-reflection MCP transports and fail-closed OS sandboxes.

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
    Client["OpenAI / KServe / Agent Caller"] --> Http["GlacierServeApp\n(HttpSimdParser + RadixTreeRouter)"]
    Http --> Reg["ModelRegistry / ContinuousBatchEngine\n(PagedBlockPool + DynamicMicroBatcher)"]
    Agent["AgentExecutionEngine"] --> Mcp["McpClient / McpServer\n(InMemoryMcpTransport / StreamMcpTransport)"]
    Mcp --> Rag["GraphRagEngine\n(HnswVectorIndex + InMemoryCsrGraph + PromptSanitizer)"]
    Mcp --> Box["OsProcessSandbox\n(Win32 Job/AppContainer | Linux clone3/seccomp)"]
```

- **Zero-Kestrel HTTP & Serving (`Glacier.Serve`):** `HttpSimdParser` (`15.1 ns/op` request-line scan) feeds `RadixTreeRouter` (`143.5 ns/op`). `ModelRegistry` warms up `IModelPredictor` versions, splits canary/shadow traffic (`TrafficSplitPolicy`), and exposes `/v1/models/*` and `/v2/models/*` REST + `application/grpc` endpoints, while `ContinuousBatchEngine` serves `/v1/chat/completions` and `/api/chat` over 16-token `PagedBlockPool` pages.
- **Grounded RAG & Sandboxed MCP (`Glacier.Rag` + `Glacier.Agent`):** `GraphRagEngine` indexes chunks and extracted triplets under `ReaderWriterLockSlim` and strips control tokens (`<|im_start|>`, `<think>`, `[INST]`) via `PromptSanitizer`. `McpServer` and `McpClient` exchange Native AOT JSON-RPC 2.0 messages (`AgentMcpJsonContext`), and `OsProcessSandbox` enforces OS isolation fail-closed.

---

## 3. Guided Walkthrough

### Before vs. After: External Microservices vs. In-Process Grounded MCP

Instead of maintaining a FastAPI container, a separate vector DB, and reflection-based JSON-RPC bindings, you can wire `GraphRagEngine`, `McpServer`, `McpClient`, and `GlacierServeApp` inside one `.NET 10` process:

```csharp
using System;
using System.Collections.Generic;
using System.Threading.Tasks;
using Glacier.Agent.Mcp;
using Glacier.Agent.Runtime;
using Glacier.Rag.Embeddings;
using Glacier.Rag.Engine;
using Glacier.Serve.Inference.Http;
using Glacier.Serve.Models;
using Glacier.Serve.Server;

// 1. Build an in-process GraphRAG index
using var rag = new GraphRagEngine(new FastHashEmbeddingModel(384));
rag.IndexDocument("SPEC-SERVE", """
    GlacierServeApp enforces TLS 1.3 and pre-body Bearer auth.
    ContinuousBatchEngine manages 16-token PagedBlockPool pages.
    """);

// 2. Expose GraphRAG retrieval as a zero-reflection MCP tool
var (clientTransport, serverTransport) = InMemoryMcpTransport.CreateConnectedPair();
await using var mcpServer = new McpServer(serverTransport, name: "rag-mcp", version: "1.0.0");
mcpServer.RegisterTool(DelegateAgentTool.Create(
    name: "query_specs",
    description: "Retrieves grounded GraphRAG context for a technical question.",
    parameterJsonSchema: """{"type":"object","properties":{"q":{"type":"string"}}}""",
    handler: args =>
    {
        HybridRetrievalResult res = rag.Retrieve(args, new RagOptions { TopK = 2, MaxGraphHops = 2 });
        return rag.BuildAugmentedPrompt(args, res);
    }));
mcpServer.Start();

await using var mcpClient = new McpClient(clientTransport);
mcpClient.Start();
await mcpClient.InitializeAsync();
McpToolCallResult ragHit = await mcpClient.CallToolAsync("query_specs", "How does PagedBlockPool manage tokens?");
Console.WriteLine($"MCP RAG chars={ragHit.Content[0].Text?.Length}");

// 3. Register a model predictor on GlacierServeApp without Kestrel
await using var registry = new ModelRegistry();
var meta = new ModelMetadata(
    "scorer", "1", "glacier",
    [new ModelTensorSpec("x", ModelDataType.FP32, [-1, 2])],
    [new ModelTensorSpec("y", ModelDataType.FP32, [-1, 1])]);

await registry.LoadVersionAsync("scorer", "1", new DelegateModelPredictor(meta, (inputs, _) =>
{
    var x = inputs[0].AsFloatSpan();
    return ValueTask.FromResult<IReadOnlyList<ModelTensor>>([ModelTensor.FromFloats("y", [1, 1], [x[0] + x[1]])]);
}), new ModelWarmupOptions(Iterations: 2));

using var app = GlacierServeApp.CreateBuilder().UseHost("127.0.0.1").UsePort(5065).Build();
app.MapModelServingEndpoints(registry);
Console.WriteLine("GlacierServeApp endpoints mapped (TF Serving v1 + KServe v2 REST/gRPC).");
```

### Wrapping `Glacier.Onnx 2.0.0` (`GraphSession` + `ExecutionWorkspace`) Inside `ModelRegistry`

Instead of shelling out to a Python Triton sidecar for tabular or vision classifiers, wrap a compiled `GraphSession` (`ExecutionWorkspace` pooled at `0 B` steady state) directly inside `DelegateModelPredictor` so KServe v2 `/v2/models/onnx-probe/infer` hits bare metal in one process:

```csharp
using Glacier.Onnx.Ir;
using Glacier.Onnx.Runtime;

using var onnxGraph = new GlacierGraph { Name = "serve_linear" };
onnxGraph.Inputs.Add(new GlacierValueInfo { Name = "x", DataType = GlacierDataType.Float32, Shape = [1, 2] });
onnxGraph.Outputs.Add(new GlacierValueInfo { Name = "y", DataType = GlacierDataType.Float32, Shape = [1, 1] });
onnxGraph.Initializers["w"] = GlacierTensor.FromFloats("w", [0.8f, 1.2f], 2, 1);
var mm = new GlacierNode { Name = "mm", OpType = GlacierOpType.MatMul };
mm.Inputs.AddRange(["x", "w"]);
mm.Outputs.Add("y");
onnxGraph.Nodes.Add(mm);

using var onnxSession = GraphSession.Compile(onnxGraph);
ExecutionWorkspace ws = onnxSession.CreateWorkspace();
var onnxMeta = new ModelMetadata("onnx-probe", "1", "glacier-onnx-v2",
    [new ModelTensorSpec("x", ModelDataType.FP32, [1, 2])],
    [new ModelTensorSpec("y", ModelDataType.FP32, [1, 1])]);

await registry.LoadVersionAsync("onnx-probe", "1", new DelegateModelPredictor(onnxMeta, (inputs, _) =>
{
    Span<float> outBuf = stackalloc float[1];
    onnxSession.Run(inputs[0].AsFloatSpan(), outBuf, ws);
    return ValueTask.FromResult<IReadOnlyList<ModelTensor>>([ModelTensor.FromFloats("y", [1, 1], outBuf.ToArray())]);
}), new ModelWarmupOptions(Iterations: 2));
```

Alongside `Glacier.Agent` MCP tools, `Glacier.Sql.Host` (`v2.0.0`) and `Glacier.Vector.Host` (`v2.0.0`) publish standalone Native AOT stdio MCP servers so external clients can query local tables and Vamana/HNSW indexes directly without wrapping custom HTTP glue.

### Run the Offline Sample Demos & Security Pre-Check

```powershell
dotnet run --project Glacier.Rag/samples/Glacier.Rag.Demo/Glacier.Rag.Demo.csproj -c Release
dotnet run --project Glacier.Agent/samples/Glacier.Agent.Demo/Glacier.Agent.Demo.csproj -c Release
dotnet run --project Glacier.Serve/samples/Glacier.Serve.Demo/Glacier.Serve.Demo.csproj -c Release
python scripts/security_check.py Glacier.Serve
```

When publishing a stdio MCP server for Claude Desktop or OpenCode, pair `StreamMcpTransport(Console.OpenStandardInput(), Console.OpenStandardOutput())` with `McpServer` (see [`Glacier.Agent/docs/mcp.md`](https://github.com/ian-cowley/Glacier.Agent/blob/main/docs/mcp.md)) and run `Glacier.Shield` (`glacier-pqc`) against production TLS endpoints before rollout.

---

## 4. Common Pitfalls & Debugging

1. **Forgetting `mcpClient.Start()` before `InitializeAsync()`:** `McpClient` starts its transport read loop in `Start()`. Calling `InitializeAsync()` without calling `Start()` leaves the handshake waiting for response dispatch.
2. **Expecting `OsProcessSandbox` to fall back silently when namespace isolation is unsupported:** When `SandboxOptions.EnableNamespaceIsolation = true` runs on an unsupported OS, `OsProcessSandbox` fails closed with `PlatformNotSupportedException` rather than running an unisolated subprocess.
3. **Holding `GraphRagEngine` write locks across remote `/v1/embeddings` calls:** `IndexDocumentAsync` and `RetrieveAsync` execute HTTP calls to `OpenAiEmbeddingModel` outside `_rwLock`. Always prefer the async overloads when using HTTP/NPU embedders so network latency never starves concurrent readers.
4. **Testing KServe/TF Serving HTTP endpoints without warming up `ModelRegistry`:** `ModelRegistry.LoadVersionAsync` runs `ModelWarmupRunner` checks before marking a version `Ready`; unready versions reject requests until warmup completes.

---

## 5. Hands-On Exercise

Wire `PagedBlockPool` (`totalBlocks: 64, layers: 4, headsKv: 2, headDim: 64, blockSize: 16`) with a `BlockTable`, append `40` tokens, verify block count and free-pool count before and after `ReleaseAll()`, and register an in-memory MCP `pool_stats` tool via `InMemoryMcpTransport` returning those block counts.

<details>
<summary>Worked Solution</summary>

```csharp
using System;
using Glacier.Agent.Mcp;
using Glacier.Agent.Runtime;
using Glacier.Serve.Inference.PagedAttention;

using var pool = new PagedBlockPool(totalBlocks: 64, layers: 4, headsKv: 2, headDim: 64, blockSize: 16);
var table = new BlockTable(pool);
for (int i = 0; i < 40; i++)
{
    table.AppendToken(out _, out _);
}

var (clientTransport, serverTransport) = InMemoryMcpTransport.CreateConnectedPair();
await using var server = new McpServer(serverTransport, "serve-mcp", "1.0.0");
server.RegisterTool(DelegateAgentTool.Create(
    name: "pool_stats",
    description: "Reports active and free PagedBlockPool counts.",
    parameterJsonSchema: """{"type":"object"}""",
    handler: _ => $"{{\"usedBlocks\":{table.BlockCount},\"freeBlocks\":{pool.FreeBlocksCount},\"totalBlocks\":{pool.TotalBlocks}}}"));
server.Start();

await using var client = new McpClient(clientTransport);
client.Start();
await client.InitializeAsync();
McpToolCallResult res = await client.CallToolAsync("pool_stats", "{}");
Console.WriteLine($"Before ReleaseAll: {res.Content[0].Text}");

table.ReleaseAll();
Console.WriteLine($"After ReleaseAll: free={pool.FreeBlocksCount}/{pool.TotalBlocks}");
```

</details>

---

## 6. Self-Check

1. **Why does `GraphRagEngine` pass retrieved chunks through `PromptSanitizer` before returning `BuildAugmentedPrompt`?**
<details>
<summary>Answer 1</summary>
Indexed documents can contain untrusted strings mimicking chat role delimiters (`<|im_start|>`, `<|eot_id|>`, `<think>`, `[INST]`). `PromptSanitizer` escapes those control tokens so document text cannot inject system or tool instructions.
</details>

2. **How does `Glacier.Serve` support both generic tensor predictors and GGUF LLMs on one HTTP listener?**
<details>
<summary>Answer 2</summary>
`RadixTreeRouter` dispatches `/v1/models/*`, `/v2/models/*`, and `/inference.GRPCInferenceService/*` to `ModelRegistry` + `DynamicMicroBatcher`, while `MapInference` registers `/v1/chat/completions`, `/api/chat`, and `/health` against `ContinuousBatchEngine` + `PagedBlockPool`.
</details>

3. **How do you expose tools from an external stdio MCP host (such as `Glacier.Vector.Host`) to `AgentExecutionEngine` without reflection?**
<details>
<summary>Answer 3</summary>
Connect `McpClient` over `StreamMcpTransport`, call `Start()` and `InitializeAsync()`, enumerate `await client.ListToolsAsync()`, and register each `McpTool` with `new McpToolAdapter(client, tool)` using source-generated `AgentMcpJsonContext`.
</details>

---

**Previous:** [Module 3: Episodic Memory & Conformal Routing](module-03.md) · **Track:** [Enterprise AI, GraphRAG & Agents](../track_02_enterprise_ai_rag.md) · **Next Track:** [Track 3: Zero-Alloc & GPU Systems](../track_03_zero_alloc_gpu.md)
