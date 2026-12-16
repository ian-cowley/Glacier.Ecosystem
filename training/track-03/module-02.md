[Training Hub](../README.md) / [Track 3: Zero-Alloc & GPU Systems](../track_03_zero_alloc_gpu.md) / **Module 2**

# Module 2: `Vector512<T>` / `Vector256<T>` SIMD Kernels & Tail-Loop Parity

**Estimated Time:** 90 minutes | **Packages:** [`Glacier.Sci`](https://github.com/ian-cowley/Glacier.Sci), [`Glacier.Vision`](https://github.com/ian-cowley/Glacier.Vision) (`v2.0.0`) | **Source:** `SimdOps.cs`, `ColorConverter.cs`

---

## Why This Matters

Managed `.NET 10` applications can match hand-written C++ intrinsics without native DLLs by dispatching across `Vector512<T>`, `Vector256<T>`, and `Vector128<T>`. The trap is input length: real audio windows, ragged image widths, and token counts have a stubborn habit of not dividing cleanly by `8`, `16`, or `64` lanes.

A single off-by-one `limit` calculation either skips trailing elements silently or reads past the end of a `Span<T>`. Studying `Glacier.Sci`'s `SimdOps.cs`, `Glacier.Vision 2.0.0`'s `ColorConverter.cs`, and `Glacier.Vector 2.0.0`'s `DistanceKernels` shows how Glacier pairs hardware-width unrolling with exact scalar tail loops.

---

## Mental Model & Architecture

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
    In["ReadOnlySpan&lt;T&gt; (len = N)"] --> V512{"Vector512.IsHardwareAccelerated\n&amp;&amp; len >= Count"}
    V512 -->|"Yes (8 doubles / 16 uints)"| L512["Vector512 Main Loop\ni += Count"]
    V512 -->|"No"| V256{"Vector256.IsHardwareAccelerated\n&amp;&amp; len >= Count"}
    V256 -->|"Yes"| L256["Vector256 Main Loop"]
    V256 -->|"No"| V128{"Vector128.IsHardwareAccelerated\n&amp;&amp; len >= Count"}
    V128 -->|"Yes"| L128["Vector128 Main Loop"]
    L512 --> Tail["Scalar Tail Loop\nfor (; i &lt; len; i++)"]
    L256 --> Tail
    L128 --> Tail
    V128 -->|"No / Short Input"| Tail

    style In fill:#181a20,stroke:#06b6d4,color:#e5e7eb
    style V512 fill:#131419,stroke:#0891b2,color:#e5e7eb
    style V256 fill:#131419,stroke:#0891b2,color:#e5e7eb
    style V128 fill:#131419,stroke:#0891b2,color:#e5e7eb
    style L512 fill:#1e2028,stroke:#8b5cf6,color:#e5e7eb
    style L256 fill:#1e2028,stroke:#8b5cf6,color:#e5e7eb
    style L128 fill:#1e2028,stroke:#8b5cf6,color:#e5e7eb
    style Tail fill:#181a20,stroke:#06b6d4,color:#e5e7eb
```

---

## Guided Walkthrough

### Pattern 1: Runtime Width Dispatch in `Glacier.Sci/Internal/SimdOps.cs`

Look at `SimdOps.Sum` (`Glacier.Sci/src/Glacier.Sci/Internal/SimdOps.cs`, lines 10–59):

```csharp
ref double ptr = ref MemoryMarshal.GetReference(data);
int i = 0;
double sum = 0.0;

if (Vector512.IsHardwareAccelerated && len >= Vector512<double>.Count)
{
    Vector512<double> acc = Vector512<double>.Zero;
    int limit = len - Vector512<double>.Count;
    for (; i <= limit; i += Vector512<double>.Count)
    {
        acc += Vector512.LoadUnsafe(ref ptr, (nuint)i);
    }
    sum = Vector512.Sum(acc);
}
// ... else if Vector256 ... else if Vector128 ...

for (; i < len; i++)
{
    sum += Unsafe.Add(ref ptr, i);
}
```

Three design details make this safe and fast:
1. **`i <= limit` where `limit = len - Count`:** Notice `len >= Count` guards against negative `limit`. Even if `len == 7` (shorter than `Vector512<double>.Count == 8`), the `if` skips directly to `Vector256` (`Count == 4`) or scalar tail.
2. **Managed `ref` without `fixed`:** `MemoryMarshal.GetReference(data)` + `Vector512.LoadUnsafe(ref ptr, (nuint)i)` avoids pinning managed arrays on the GC heap.
3. **Single horizontal reduction outside the loop:** `Vector512.Sum(acc)` runs once after all vector iterations finish, keeping the inner loop free of cross-lane shuffles.

### Pattern 2: Pixel Packing & Cascading Narrowing in `Glacier.Vision/Color/ColorConverter.cs`

Compare `SimdOps` (`if / else if`) with `ColorConverter.Rgba32ToGray8` (`Glacier.Vision/src/Glacier.Vision/Color/ColorConverter.cs`, lines 124–213):

```csharp
int x = 0;
if (Vector512.IsHardwareAccelerated)
{
    for (; x + 16 <= width; x += 16)
    {
        Vector512<uint> px = Unsafe.ReadUnaligned<Vector512<uint>>(pSrc + x);
        Vector512<uint> r = px & mask;
        Vector512<uint> g = (px >> 8) & mask;
        Vector512<uint> b = (px >> 16) & mask;
        Vector512<uint> lum = (r * wR + g * wG + b * wB + bias) >> 8;

        Vector512<ushort> lum16 = Vector512.Narrow(lum, lum);
        Vector256<byte> lum8 = Vector512.Narrow(lum16, lum16).GetLower();
        Unsafe.WriteUnaligned(pDst + x, lum8.GetLower());
    }
}
if (Vector256.IsHardwareAccelerated)
{
    for (; x + 8 <= width; x += 8) { /* handles 8..15 remainder */ }
}
if (Vector128.IsHardwareAccelerated)
{
    for (; x + 4 <= width; x += 4) { /* handles 4..7 remainder */ }
}
for (; x < width; x++)
{
    /* handles 0..3 scalar remainder */
}
```

Notice the difference! `Rgba32ToGray8` uses **cascading `if` blocks** (sharing `x`) rather than `else if`, so a `29`-pixel row processes `16` pixels in AVX-512, `8` in AVX2, `4` in SSE/NEON, and only `1` in the scalar tail. Meanwhile `ConvertRgb24RowToGray8` (`ColorConverter.cs`, lines 74–109) de-interleaves 3-byte `Rgb24` pixels with three `Vector128.Shuffle` masks (`Rgb0ShuffleR/G/B`, `Rgb1ShuffleR/G/B`, `Rgb2ShuffleR/G/B`) before widening to `Vector256<ushort>` for fixed-point BT.601 math (`(77*R + 150*G + 29*B + 128) >> 8`).

### Verifying Tail-Loop & Numerical Parity via `dotnet test`

Run the existing SIMD and image parity test suites:

```powershell
dotnet test Glacier.Sci/tests/Glacier.Sci.Tests/Glacier.Sci.Tests.csproj -c Release -p:NuGetAudit=false
dotnet test Glacier.Vision/tests/Glacier.Vision.Tests/Glacier.Vision.Tests.csproj -c Release -p:NuGetAudit=false --filter "Hardware!=Gpu"
dotnet test Glacier.Vector/tests/Glacier.Vector.Tests/Glacier.Vector.Tests.csproj -c Release -p:NuGetAudit=false --filter "Hardware!=Gpu"
```

---

## Common Pitfalls & Debugging

1. **Integer overflow on `int limit = len - Count` without `len >= Count`:** If `len = 3` and `Count = 8`, `len - Count` is `-5` (`i <= -5` is false), which looks safe—unless `len` is `nuint` or unsigned, where `3u - 8u` wraps to `uint.MaxValue - 4` and triggers an immediate access violation. Always guard with `len >= Count`.
2. **Non-associative floating-point differences (`Sum`):** `Vector512.Sum` reduces 8 partial lanes in a tree order that differs slightly from left-to-right scalar addition (`~1e-13` relative error on `double`). Assert parity within `< 1e-12` for FP64 or `< 1e-5` for FP32, and reserve bit-exact `Assert.Equal` for integer bit-shifts like `(77*R + 150*G + 29*B + 128) >> 8`.
3. **Unaligned vector reads on `Span<byte>`:** `Vector512.Load` requires 64-byte alignment on some instructions unless unaligned loads are used. Use `Vector512.LoadUnsafe` or `Unsafe.ReadUnaligned<Vector512<T>>` when reading arbitrary offsets or `byte*` pixel strides.
4. **Testing only powers of two (`1024`, `4096`):** Power-of-two test inputs never execute the scalar tail loop at all. Always include `n = 0, 1, 3, 7, 17` alongside `4096`.

---

## Hands-On Exercise

Write an xUnit `[Theory]` verifying `DescriptiveStats.Sum` across `n = 0, 1, 3, 7, 17, 4096` against a naive scalar reference, checking non-empty sums within `1e-12` relative tolerance (and confirming `n = 0` returns `0.0`).

<details>
<summary>Worked Solution</summary>

```csharp
using System;
using Glacier.Sci.Stats;
using Xunit;

public sealed class SimdTailParityTests
{
    [Theory]
    [InlineData(0)]
    [InlineData(1)]
    [InlineData(3)]
    [InlineData(7)]
    [InlineData(17)]
    [InlineData(4096)]
    public void Sum_MatchesScalarReferenceAcrossTailLengths(int length)
    {
        double[] data = new double[length];
        double expected = 0.0;
        for (int i = 0; i < length; i++)
        {
            double val = Math.Sin(i * 0.17) * 3.5 + (i % 5);
            data[i] = val;
            expected += val;
        }

        double actual = DescriptiveStats.Sum(data);

        if (length == 0)
        {
            Assert.Equal(0.0, actual);
        }
        else
        {
            double tol = Math.Max(1e-12, Math.Abs(expected) * 1e-12);
            Assert.InRange(Math.Abs(actual - expected), 0.0, tol);
        }
    }
}
```

</details>

---

## Self-Check

1. Why does `ColorConverter.Rgba32ToGray8` cascade `if (Vector512...)` -> `if (Vector256...)` -> `if (Vector128...)` instead of `else if` like `SimdOps.Sum`?
<details>
<summary>Answer</summary>
Cascading `if` statements drain remainders of `8–15` and `4–7` pixels at SIMD width before entering the scalar loop, whereas `SimdOps.Sum` keeps one wide loop and lets the scalar tail handle at most `Count - 1` elements.
</details>

2. Why must floating-point SIMD reductions use an epsilon check (`< 1e-12`) against a scalar loop rather than exact bitwise equality?
<details>
<summary>Answer</summary>
IEEE-754 addition is not strictly associative; accumulating into 4 or 8 parallel vector lanes changes rounding order compared to sequential scalar accumulation.
</details>

3. Which helper lets `SimdOps.Sum` step through `ReadOnlySpan<double>` without a `fixed` block?
<details>
<summary>Answer</summary>
`MemoryMarshal.GetReference(data)` paired with `Vector512.LoadUnsafe(ref ptr, (nuint)i)` and `Unsafe.Add(ref ptr, i)`.
</details>

---

**Previous:** [Module 1: `Span<T>` Arenas & `0 B` Hot Paths](module-01.md) | **Track:** [Track 3: Zero-Alloc & GPU Systems](../track_03_zero_alloc_gpu.md) | **Next:** [Module 3: Autograd, Quantization & LoRA](module-03.md)
