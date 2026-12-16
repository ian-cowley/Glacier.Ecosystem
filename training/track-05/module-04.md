[Training Hub](../README.md) / [Track 5: v2.0.0 Edge AI, Native UI & Graphics](../track_05_v2_edge_ui_graphics.md) / **Module 4**

# Module 4: `Glacier.Game 2.0` ECS/Physics & `Glacier.Data 2.0` / `Formats 2.0` Pipelines

**Estimated Time:** 90 minutes | **Packages:** [`Glacier.Game`](https://github.com/ian-cowley/Glacier.Game) (`v2.0.0`), [`Glacier.Formats`](https://github.com/ian-cowley/Glacier.Formats) (`v2.0.0`), [`Glacier.Data`](https://github.com/ian-cowley/Glacier.Data) (`v2.0.0`) | **Companion Labs:** [`12_formats_v2_and_data_loader_lab.glnb`](../labs/12_formats_v2_and_data_loader_lab.glnb) · [`14_game_v2_ecs_physics_and_graphics_lab.glnb`](../labs/14_game_v2_ecs_physics_and_graphics_lab.glnb)

---

## 1. Why This Matters

Real-time games and deep-learning training pipelines share an unforgiving constraint: if your frame loop or data loader allocates managed objects per step, the fastest GPU in the rack spends half its time waiting on CPU stalls. `Glacier.Game 2.0.0` packs components into 64-byte-aligned SoA archetype tables (`World`), schedules systems with disjoint component masks in parallel DAG waves (`SystemScheduler`), resolves fast-moving bodies with `DynamicBvh2D`/`3D`, swept CCD, and `XpbdSolver2D`/`3D`, mixes lock-free SIMD audio (`AudioMixer`), and drives instanced sprites on D3D12/Vulkan (`GpuSpriteRenderer`) or `GlacierGraphicsGameRenderer`.

On the data-engineering side, `Glacier.Formats 2.0.0` reads and writes Parquet v2 (`DATA_PAGE_V2`, `Zstd`, `LZ4_RAW`, `DeltaBinaryPacked`, `ByteStreamSplit`, `ColumnIndex`/`OffsetIndex`, Split Block `ParquetBloomFilter`) plus standard `ARROW1` IPC, feeding `Glacier.Data 2.0.0` (`ShardedParquetDataset`, `WebDataset`, `PinnedBatchMemoryPool`, `AsyncPrefetchDataLoader`, `AmpDType.BFloat16`/`Float16` + `GradScaler`, `ZeroShardedCoordinator`, and `FsdpShardGroup`) at zero reflection overhead.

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
    Pq["Glacier.Formats 2.0\nParquet v2 (Zstd + Bloom) & ARROW1"] --> Loader["Glacier.Data 2.0\nShardedParquetDataset + PinnedBatchMemoryPool"]
    Loader --> Train["GlacierModel (BF16/FP16 + GradScaler)\n+ FsdpShardGroup / ZeroShardedCoordinator"]
    Ecs["Glacier.Game 2.0 World\n256-Bit Archetypes + SystemScheduler DAG"] --> Phys["DynamicBvh2D/3D + XpbdSolver2D + CCD"]
    Phys --> Render["GpuSpriteRenderer (D3D12/Vulkan)\nor GlacierGraphicsGameRenderer"]
    Ecs -->|"GpuGameBridge"| Tensor["Glacier.Tensor 2.0 DeviceResidentTensor"]
```

---

## 3. Guided Walkthrough

### Step A: Parquet v2 Bloom Pruning + `Glacier.Data 2.0` AMP Training

In [Lab 12](../labs/12_formats_v2_and_data_loader_lab.glnb), `ParquetWriter` writes `DATA_PAGE_V2` with `Zstd` and Split Block Bloom filters, `ParquetReader` prunes chunks using `ParquetPredicate.Eq`, and `ShardedParquetDataset` + `AsyncPrefetchDataLoader` feed `GlacierModel` under `AmpDType.BFloat16`:

```csharp
using Glacier.Data;
using Glacier.Data.Training;
using Glacier.Formats.Arrow;
using Glacier.Formats.Parquet;
using Glacier.Polaris;
using Glacier.Polaris.Data;

using var df = new DataFrame([
    new Float32Series("x0", [0.1f, 0.2f, 0.8f, 0.9f]),
    new Float32Series("x1", [0.2f, 0.3f, 0.7f, 0.8f]),
    new Int32Series("y", [0, 0, 1, 1]),
    Utf8StringSeries.FromStrings("split", ["train", "train", "eval", "eval"])
]);

ParquetWriter.WriteFile("shard_0.parquet", df.ToArrowRecordBatch(), new ParquetWriteOptions
{
    Codec = CompressionCodec.Zstd,
    PageVersion = ParquetPageVersion.V2,
    WriteBloomFilters = true,
    WritePageIndex = true
});

ParquetReadResult filtered = ParquetReader.ReadFile("shard_0.parquet", new ParquetReadOptions
{
    Columns = ["x0", "y"],
    Predicate = ParquetPredicate.Eq("split", ParquetValue.FromString("train"))
});
```

And when training with `AmpDType.Float16`, `GradScaler` intercepts `Infinity`/`NaN` gradient overflows before `optimizer.Step()` can poison model weights, backing off `ScaleFactor` cleanly (`backoffFactor: 0.5f`).

### Step B: Parallel ECS, `XpbdSolver2D` With Swept CCD & `GlacierGraphicsGameRenderer`

In [Lab 14](../labs/14_game_v2_ecs_physics_and_graphics_lab.glnb), `World` spawns unmanaged entities in cache-contiguous SoA tables, `XpbdSolver2D` clamps high-velocity trajectories with `CcdBody2D` so fast objects stop tunneling through thin floors, and `GlacierGraphicsGameRenderer` renders instanced sprites headlessly without needing a live display window:

```csharp
using System.Numerics;
using Glacier.Game.Ecs;
using Glacier.Game.Physics;
using Glacier.Game.Rendering;

using var world = new World(initialCapacity: 256);
Entity floor = world.CreateEntity(new Position2D(160f, 200f), new Velocity2D(0f, 0f), RigidBody2D.Static());
world.AddComponent(floor, new AABB2D(-140f, -10f, 140f, 10f));

Entity ball = world.CreateEntity(new Position2D(160f, 40f), new Velocity2D(0f, 600f), RigidBody2D.Dynamic());
world.AddComponent(ball, new CircleCollider2D(12f));
world.AddComponent(ball, new CcdBody2D(enabled: true, motionThreshold: 0.25f));

using var solver = new XpbdSolver2D(substeps: 4) { GravityY = 400f };
for (int t = 0; t < 30; t++) solver.Update(world, 1f / 60f);

Position2D p = world.GetComponent<Position2D>(ball);
using var renderer = new GlacierGraphicsGameRenderer(320, 240);
renderer.Begin(Matrix3x2.Identity);
renderer.DrawInstancedSprites([new SpriteInstanceData(p.X - 12f, p.Y - 12f, 24f, 24f, new Color32(6, 182, 212, 255))]);
renderer.End();
renderer.Present();
```

Run the verified demos locally:

```powershell
dotnet run -c Release -p:NuGetAudit=false --project Glacier.Data/samples/Glacier.Data.Demo/Glacier.Data.Demo.csproj
dotnet run -c Release -p:NuGetAudit=false --project Glacier.Game/samples/Glacier.Game.Sample/Glacier.Game.Sample.csproj -- --headless
```

---

## 4. Common Pitfalls & Debugging

1. **Expecting row-level filtering from Parquet Bloom/page pruning alone:** `ParquetReader` prunes row groups and pages (`ColumnIndex`/`OffsetIndex`/`ParquetBloomFilter`) at I/O granularity, returning matching pages rather than filtering every individual row inside a surviving page. Apply row-level `Polaris` filters afterward when exact row filtering is needed.
2. **Omitting `CcdBody2D` on fast bullets or falling spheres:** Without `CcdBody2D`, a particle moving more than its own radius in `dt / Substeps` skips cleanly past thin static `AABB2D` walls.
3. **Mutating structural `World` state directly inside parallel `IScheduledSystem` waves:** Adding or removing components mid-wave invalidates archetype spans across worker threads. Stage structural edits through `EntityCommandBuffer` and flush between waves.
4. **Disposing `PinnedBatchMemoryPool` while `AsyncPrefetchDataLoader` is still enumerating:** Keep the pool alive across the entire `foreach` loop or wrap both in nested `using` blocks.

---

## 5. Hands-On Exercise

Open [Lab 12](../labs/12_formats_v2_and_data_loader_lab.glnb) and [Lab 14](../labs/14_game_v2_ecs_physics_and_graphics_lab.glnb), or combine both packages: write `100` ECS `Position2D` records out to an in-memory `Parquet v2` byte buffer (`ParquetWriter.WriteToBytes`) and read back only the `x` column via `ParquetReader.ReadFromBytes(..., new ParquetReadOptions { Columns = ["x"] })`.

<details>
<summary>Worked Solution</summary>

```csharp
using System;
using Glacier.Formats.Arrow;
using Glacier.Formats.Parquet;
using Glacier.Game.Ecs;
using Glacier.Game.Physics;
using Glacier.Polaris;
using Glacier.Polaris.Data;

using var world = new World(initialCapacity: 128);
float[] xs = new float[100];
float[] ys = new float[100];
for (int i = 0; i < 100; i++)
{
    Entity e = world.CreateEntity(new Position2D(i * 1.5f, i * 0.5f), new Velocity2D(1f, 0f));
    var pos = world.GetComponent<Position2D>(e);
    xs[i] = pos.X;
    ys[i] = pos.Y;
}

using var df = new DataFrame([new Float32Series("x", xs), new Float32Series("y", ys)]);
byte[] pqBytes = ParquetWriter.WriteToBytes(df.ToArrowRecordBatch(), new ParquetWriteOptions
{
    Codec = CompressionCodec.Zstd,
    PageVersion = ParquetPageVersion.V2
});

ParquetReadResult read = ParquetReader.ReadFromBytes(pqBytes, new ParquetReadOptions { Columns = ["x"] });
Console.WriteLine($"Parquet v2 bytes={pqBytes.Length}, projectedCols={read.Batches[0].ColumnCount}, rows={read.Batches[0].RowCount}");
```

</details>

---

## 6. Self-Check

1. **What does `ParquetWriteOptions.WriteBloomFilters = true` add to a Parquet v2 file?**
   <details>
   <summary>Answer</summary>
   It writes `XxHash64`-hashed Split Block Bloom Filters per column chunk so `ParquetReader` can skip entire row groups on `ParquetPredicate.Eq` lookups when a value is guaranteed absent.
   </details>

2. **How does `SystemScheduler` decide which ECS systems can run concurrently?**
   <details>
   <summary>Answer</summary>
   Each `IScheduledSystem` declares its `Reads<T>()` and `Writes<T>()` masks in `Describe(ref SystemAccessBuilder)`; systems with non-conflicting read/write masks execute in parallel DAG waves.
   </details>

3. **What does `GradScaler.Step` return when `FoundInf` is `true`?**
   <details>
   <summary>Answer</summary>
   It skips `optimizer.Step()` and returns `false`, letting `scaler.Update()` halve the loss scale factor instead of writing `NaN`/`Infinity` into model parameters.
   </details>

---

[Previous: Module 3 — Vision 2.0 & Graphics 2.0](module-03.md) · [Track 5 Overview](../track_05_v2_edge_ui_graphics.md) · [Training Hub](../README.md)
