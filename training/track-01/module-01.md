# Module 1: DataFrames & Embedded SQL

**Track:** [Track 1: Python to Glacier](../track_01_python_to_glacier.md) · **Module:** 1 of 4 · **Estimated Time:** 60–90 minutes  
**Packages:** [`Glacier.Polaris`](https://github.com/ian-cowley/Glacier.Polaris), [`Glacier.Sql`](https://github.com/ian-cowley/Glacier.Sql) (`v2.0.0`), [`Glacier.Formats`](https://github.com/ian-cowley/Glacier.Formats) (`v2.0.0`)  
**Companion Lab & Demos:** [`labs/01_polaris_and_sql_lab.glnb`](../labs/01_polaris_and_sql_lab.glnb) · `Glacier.Sql/samples/Glacier.Sql.Demo` · `Glacier.Formats/samples/Glacier.Formats.Demo`

---

## 1. Why This Matters

In Python, analytical teams frequently load CSV or Parquet files with Pandas or Polars, register the DataFrame inside DuckDB or SQLite to run SQL joins, and serialize results back to disk across Arrow or Pickle. Every boundary between Python objects, native C extensions, and SQL engines copies buffers or forces boxing overhead.

`Glacier.Polaris`, `Glacier.Sql 2.0.0`, and `Glacier.Formats 2.0.0` collapse those three layers into one `.NET 10` process. Columns live in 64-byte aligned unmanaged slabs (`NativeMemoryOwner<T>`), `Glacier.Sql 2.0.0` compiles analytical T-SQL (`WITH [RECURSIVE]` CTEs, window functions, `UNION`/`INTERSECT`/`EXCEPT`, range joins, direct Parquet/CSV/IPC queries, and prepared statements) into vectorized `LazyFrame` plans, and `Glacier.Formats 2.0.0` handles Parquet v1 & v2 (`DATA_PAGE_V2`, `Zstd`, `LZ4_RAW`, Bloom filters), standard Apache Arrow FlatBuffers IPC (`ARROW1`), and Compact Columnar IPC v2 in pure C# with Native AOT compatibility.

---

## 2. Mental Model & Architecture

Instead of storing boxed `object[]` rows, `Glacier.Polaris` stores each column in a typed `ISeries` (`Int32Series`, `Float64Series`, `Utf8StringSeries`) backed by unmanaged memory and a little-endian `ValidityMask` for three-valued `KleeneBool` nulls. `Glacier.Sql` parses T-SQL through `SqlLexer` and `TSqlParser`, lowers `SELECT` plans into `LazyFrame` graphs over `TableBufferPool`, and persists mutations via a CRC32-verified Write-Ahead Log (`glacier.wal`) and atomic `.ipc` checkpoints powered by `Glacier.Formats`.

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
    Csv["CSV / Parquet v2 / ARROW1\n(ISeries Columns)"] --> Lazy["Polaris LazyFrame\n(QueryOptimizer Pushdown)"]
    Sql["T-SQL 2.0 Query\n(CTEs, Windows, Set Ops, Params)"] --> Plan["Cost-Based QueryPlanner\n(View & Join Reordering)"]
    Plan --> Lazy
    Lazy --> Simd["AVX-512 / AVX2 Kernels\n(Filter, Radix Sort, Hash GroupBy)"]
    Simd --> Store["TableBufferPool + glacier.wal\n(CRC32 + Atomic .ipc)"]
    Store --> Formats["Glacier.Formats 2.0\n(Parquet v2 Zstd/Bloom & ARROW1 / Compact IPC v2)"]
```

---

## 3. Guided Walkthrough: Pandas & DuckDB to Glacier C#

### Step A: Python Pandas/Polars vs. `Glacier.Polaris`

In Python, filtering and adding a derived column looks like this:

```python
import polars as pl

result = (
    pl.scan_csv("employees.csv")
    .filter(pl.col("Salary") > 50_000)
    .with_columns((pl.col("Salary") * 1.1).alias("SalaryWithBonus"))
    .select(["Name", "SalaryWithBonus"])
    .collect()
)
```

In `Glacier.Polaris`, `LazyFrame.ScanCsv` builds the logical plan first so `QueryOptimizer` pushes the predicate and column projection down to the CSV reader before reading rows into memory:

```csharp
using Glacier.Polaris;
using Glacier.Polaris.Data;

using DataFrame result = await LazyFrame.ScanCsv("employees.csv")
    .Filter(e => Expr.Col("Salary") > 50_000)
    .WithColumns((Expr.Col("Salary") * 1.1).Alias("SalaryWithBonus"))
    .Select(Expr.Col("Name"), Expr.Col("SalaryWithBonus"))
    .Collect();
```

Notice `using DataFrame result`: every `ISeries` owns an `IMemoryOwner<T>` (`NativeMemoryOwner<T>`), so disposing the `DataFrame` releases native buffers deterministically instead of waiting for a GC finalizer.

### Step B: Querying a `DataFrame` with `Glacier.Sql` (`Glacier.Sql.Demo`)

When stakeholders want standard SQL `GROUP BY` or transactional constraints, `CatalogManager` and `TableStorage.WriteTable` let you register a `Glacier.Polaris.DataFrame` as an `.ipc`-backed table and query it with `SqlEngine`:

```csharp
using var df = new DataFrame(new ISeries[]
{
    new Int32Series("OrderId", new[] { 101, 102, 103, 104, 105 }),
    Utf8StringSeries.FromStrings("Region", new[] { "North", "South", "North", "West", "South" }),
    new Float64Series("Revenue", new[] { 125.50, 210.00, 89.25, 340.00, 145.75 })
});

using var catalog = new CatalogManager(demoDir);
catalog.AddTable("sales", new List<ColumnMetadata>
{
    new() { Name = "OrderId", DataType = "INT", IsNullable = false, IsPrimaryKey = true },
    new() { Name = "Region", DataType = "VARCHAR", IsNullable = false },
    new() { Name = "Revenue", DataType = "FLOAT", IsNullable = false }
});

TableMetadata meta = catalog.GetTable("sales")!;
TableStorage.WriteTable(df, meta.BackingFile, catalog.BufferPool);

var engine = new SqlEngine(catalog);
var context = new Glacier.Sql.Engine.ExecutionContext(catalog);
ExecuteResult res = await engine.ExecuteAsync(
    "SELECT Region, COUNT(OrderId) AS OrderCount, SUM(Revenue) AS TotalRevenue " +
    "FROM sales GROUP BY Region ORDER BY TotalRevenue DESC;",
    context);
```

Run the verified sample from the workspace root:

```powershell
dotnet run --project Glacier.Sql/samples/Glacier.Sql.Demo/Glacier.Sql.Demo.csproj -c Release
```

Expected output:

```text
Glacier.Sql Demo — 3 grouped regions:
  South    | Orders=2 | Total=355.75
  West     | Orders=1 | Total=340
  North    | Orders=2 | Total=214.75
```

### Step C: Analytical SQL (`Glacier.Sql 2.0.0`) & Parquet v2 / Arrow IPC (`Glacier.Formats 2.0.0`)

`Glacier.Sql 2.0.0` adds `WITH [RECURSIVE]` CTEs, window functions (`OVER (PARTITION BY ... ORDER BY ... ROWS/RANGE BETWEEN ...)`), `UNION`/`INTERSECT`/`EXCEPT`, range joins, direct queries over `'path.parquet'` / `'path.csv'` / `'path.ipc'`, and `SqlEngine.Prepare(sql)` parameterized statements (`17.89 us` prepared execution and `140.24 us` partitioned running sum on 200 rows in Release benchmarks).

For external tools (DuckDB, PyArrow, Spark), export Parquet v1 or Parquet v2 (`DATA_PAGE_V2`, `Zstd`, `DELTA_BINARY_PACKED`, `BYTE_STREAM_SPLIT`, `ColumnIndex`/`OffsetIndex`, Split Block `ParquetBloomFilter` via `XxHash64`), or standard Apache Arrow FlatBuffers IPC (`ApacheArrowIpcWriter` `ARROW1` files with `Zstd`/`LZ4_FRAME` `BodyCompression`, `10.858 ms` write / `3.043 ms` read for `100k` rows). For fast intra-Glacier transport, use `ArrowStreamWriter` (Compact IPC v1/v2, `0.027 ms` write / `0.131 ms` read for `100k` rows):

```powershell
dotnet run --project Glacier.Formats/samples/Glacier.Formats.Demo/Glacier.Formats.Demo.csproj -c Release
```

Expected output:

```text
Parquet v1 (Snappy): 213 B, 4 rows, CRC-32C=0x4D451706
Compact IPC v1: 192 B, 2 cols, 4 rows verified exact.
```

---

## 4. Common Pitfalls & Debugging

1. **Confusing Glacier Compact IPC with standard Apache Arrow FlatBuffers (`ARROW1`):** `ArrowStreamWriter` emits Glacier Compact Columnar IPC (`GARR`), whereas `ApacheArrowIpcWriter` emits standard Apache Arrow FlatBuffers streams and `ARROW1` random-access files for PyArrow and `Apache.Arrow` interop. Use `ParquetWriter` or `ApacheArrowIpcWriter` whenever interchanging files outside Glacier.
2. **Leaking unmanaged columns inside loops:** Creating temporary `DataFrame` or `ISeries` objects inside a tight batch loop without `using` holds unmanaged `NativeMemoryOwner<T>` slabs until finalization. Always wrap short-lived `DataFrame` results in `using`.
3. **Printing `res.DataFrame` directly with `Console.WriteLine`:** `DataFrame` does not override `ToString()` with a formatted grid; inspect values with `res.DataFrame.ToDictionary()`, `GetColumn(name)`, or `Display(df)` inside `Glacier.Notebook`.
4. **Skipping `catalog.Checkpoint()` after heavy `INSERT`/`UPDATE` batches:** Uncheckpointed writes remain durable in `glacier.wal`, but startup replay grows until `Checkpoint()` flushes dirty `CommittedSnapshot` buffers to atomic `.ipc` files and truncates the WAL.

---

## 5. Hands-On Exercise

Build a small in-memory `DataFrame` with 6 sensor readings (`SensorId`, `Zone`, `TempC`), write it into a temporary `CatalogManager` table named `readings`, filter out readings below `20.0`, and compute `COUNT(SensorId)` and `AVG(TempC)` grouped by `Zone` in ascending `Zone` order, then serialize the underlying `ArrowRecordBatch` to Snappy Parquet bytes and verify `Crc32c.Compute` returns a non-zero checksum.

<details>
<summary>Worked Solution</summary>

```csharp
using System.Runtime.InteropServices;
using Glacier.Formats.Arrow;
using Glacier.Formats.Hashing;
using Glacier.Formats.Parquet;
using Glacier.Polaris;
using Glacier.Polaris.Data;
using Glacier.Sql.Catalog;
using Glacier.Sql.Engine;

string tempDir = Path.Combine(Path.GetTempPath(), "SqlEx_" + Guid.NewGuid().ToString("N"));
try
{
    int[] ids = [1, 2, 3, 4, 5, 6];
    double[] temps = [18.5, 22.0, 24.5, 19.0, 26.0, 21.5];

    using var df = new DataFrame(new ISeries[]
    {
        new Int32Series("SensorId", ids),
        Utf8StringSeries.FromStrings("Zone", new[] { "A", "A", "B", "B", "A", "B" }),
        new Float64Series("TempC", temps)
    });

    using var catalog = new CatalogManager(tempDir);
    catalog.AddTable("readings", new List<ColumnMetadata>
    {
        new() { Name = "SensorId", DataType = "INT", IsNullable = false, IsPrimaryKey = true },
        new() { Name = "Zone", DataType = "VARCHAR", IsNullable = false },
        new() { Name = "TempC", DataType = "FLOAT", IsNullable = false }
    });
    TableStorage.WriteTable(df, catalog.GetTable("readings")!.BackingFile, catalog.BufferPool);

    var engine = new SqlEngine(catalog);
    var ctx = new Glacier.Sql.Engine.ExecutionContext(catalog);
    ExecuteResult res = await engine.ExecuteAsync(
        "SELECT Zone, COUNT(SensorId) AS ReadingCount, AVG(TempC) AS AvgTemp " +
        "FROM readings WHERE TempC >= 20.0 GROUP BY Zone ORDER BY Zone ASC;", ctx);

    var rows = res.DataFrame!.ToDictionary();
    for (int i = 0; i < res.DataFrame.RowCount; i++)
    {
        Console.WriteLine($"{rows["Zone"][i]} | count={rows["ReadingCount"][i]} | avg={rows["AvgTemp"][i]:F2}");
    }

    var idField = new ArrowField("SensorId", ArrowType.Int32, isNullable: false);
    var tempField = new ArrowField("TempC", ArrowType.Double, isNullable: false);
    var schema = new ArrowSchema([idField, tempField]);
    var batch = new ArrowRecordBatch(schema, ids.Length,
    [
        new ArrowColumn(idField, ids.Length, 0, ReadOnlyMemory<byte>.Empty, ReadOnlyMemory<byte>.Empty, MemoryMarshal.AsBytes(ids.AsSpan()).ToArray()),
        new ArrowColumn(tempField, temps.Length, 0, ReadOnlyMemory<byte>.Empty, ReadOnlyMemory<byte>.Empty, MemoryMarshal.AsBytes(temps.AsSpan()).ToArray())
    ]);
    byte[] parquet = ParquetWriter.WriteToBytes(batch, CompressionCodec.Snappy);
    Console.WriteLine($"Parquet={parquet.Length} B, CRC-32C=0x{Crc32c.Compute(parquet):X8}");
}
finally
{
    if (Directory.Exists(tempDir)) Directory.Delete(tempDir, recursive: true);
}
```

</details>

---

## 6. Self-Check

1. Why does `LazyFrame.ScanCsv(...).Filter(...).Select(...).Collect()` allocate less memory than eager `ReadCsv` followed by `Filter`?
<details>
<summary>Answer</summary>
`QueryOptimizer` runs `PredicatePushdownVisitor` and `ProjectionPushdownVisitor` over the logical plan before scanning, skipping unneeded columns at the reader and filtering early rather than materializing full intermediate columns.
</details>

2. When should you export a `DataFrame` with `ParquetWriter` / `ApacheArrowIpcWriter` vs. `ArrowStreamWriter`?
<details>
<summary>Answer</summary>
Use `ParquetWriter` (v1 or v2 with `Zstd`/`Bloom` pruning) or `ApacheArrowIpcWriter` (`ARROW1` FlatBuffers) for cross-tool compatibility with Python, PyArrow, or DuckDB. Use `ArrowStreamWriter` (Compact IPC v1/v2) for fast intra-Glacier checkpoints and process-local IPC where external FlatBuffers framing is not required.
</details>

3. What protects committed `Glacier.Sql` mutations between checkpoints if the process crashes mid-write?
<details>
<summary>Answer</summary>
`WalWriter` frames every transaction record with an IEEE 802.3 CRC32 checksum inside `glacier.wal`. On reopen, `CatalogManager.Load()` stops cleanly at torn EOF tails and replays only committed transactions past the last checkpoint LSN.
</details>

---

**Navigation:** [Track 1 Overview](../track_01_python_to_glacier.md) · [Next: Module 2 — Signal Processing, FFT & Statistics](module-02.md)
