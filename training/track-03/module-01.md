[Training Hub](../README.md) / [Track 3: Zero-Alloc & GPU Systems](../track_03_zero_alloc_gpu.md) / **Module 1**

# Module 1: `Span<T>` Arenas, `ArrayPool<T>` & Steady-State `0 B` Hot Paths

**Estimated Time:** 90 minutes | **Packages:** [`Glacier.Sci`](https://github.com/ian-cowley/Glacier.Sci), [`Glacier.Vision`](https://github.com/ian-cowley/Glacier.Vision) (`v2.0.0`, `VisionArena`, `PinnedImageBuffer<T>`) | **Demo:** `Glacier.Sci/samples/Glacier.Sci.Demo`

---

## Why This Matters

In low-latency signal pipelines, vision filters, and token-decode loops, allocating small temporary arrays on every call looks harmless in isolation—until you run at `10,000+` calls per second and watch Gen0 turn into your bottleneck. Those `double[]` and `float[]` buffers trigger background GC pauses right when callers expect predictable sub-millisecond timing.

Glacier libraries separate **setup allocation** (one-time workspace creation or caller-owned output buffers) from **steady-state execution** (`0 B` managed heap growth inside hot loops). `Glacier.Vision 2.0.0` takes this further with `VisionArena` (`VisionArena.ThreadShared.EnterScope()`) for bump-allocated 64-byte-aligned scratch slabs, while `Glacier.Onnx 2.0.0` reuses `ExecutionWorkspace` across runs. You verify that guarantee with `GC.GetAllocatedBytesForCurrentThread()` after JIT warm-up rather than guessing from code inspection.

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
flowchart LR
    Caller["Caller Buffer\nT[] / Memory&lt;T&gt;"] -->|"ReadOnlySpan&lt;T&gt; / Span&lt;T&gt;"| Hot["Hot Kernel\n(DescriptiveStats / Fft)"]
    Hot -->|"n <= 256"| Stack["stackalloc Buffer\n(CPU Stack Frame)"]
    Hot -->|"n > 256"| Pool["ArrayPool&lt;T&gt;.Shared\n(Rent + try/finally Return)"]
    Hot -->|"Post-JIT Probe"| Guard["GC.GetAllocatedBytesForCurrentThread()\nDelta == 0 B"]

    style Caller fill:#181a20,stroke:#06b6d4,color:#e5e7eb
    style Hot fill:#1e2028,stroke:#8b5cf6,color:#e5e7eb
    style Stack fill:#131419,stroke:#0891b2,color:#e5e7eb
    style Pool fill:#131419,stroke:#0891b2,color:#e5e7eb
    style Guard fill:#181a20,stroke:#06b6d4,color:#e5e7eb
```

---

## Guided Walkthrough

### Before: Naive Per-Call Allocation

A typical helper allocates a new intermediate array on every call and returns a newly allocated result array:

```csharp
static double[] ComputeCenteredEnergyNaive(double[] signal)
{
    double sum = 0.0;
    for (int i = 0; i < signal.Length; i++) sum += signal[i];
    double mean = sum / signal.Length;

    var centered = new double[signal.Length]; // Allocates on every call
    for (int i = 0; i < signal.Length; i++)
    {
        double d = signal[i] - mean;
        centered[i] = d * d;
    }
    return centered;
}
```

At `n = 1024`, each call allocates `8,216 B` (`8192 B` payload + `24 B` array header) on the managed heap.

### After: Caller-Owned `Span<T>` + Pooled Scratch

Passing `ReadOnlySpan<double>` in and `Span<double>` out lets callers reuse one pre-allocated slice or `ArrayPool<T>.Shared` rental across millions of frames:

```csharp
using System;
using System.Buffers;
using Glacier.Sci.Stats;

static void ComputeCenteredEnergySpan(ReadOnlySpan<double> signal, Span<double> destination)
{
    if (destination.Length < signal.Length)
        throw new ArgumentException("Destination span is shorter than input.", nameof(destination));

    double mean = DescriptiveStats.Mean(signal);
    for (int i = 0; i < signal.Length; i++)
    {
        double d = signal[i] - mean;
        destination[i] = d * d;
    }
}
```

When a kernel needs internal scratch buffers (for example, `Fft.Forward` twiddle steps or filter delay lines), split by size:
1. Small fixed bounds (`<= 256` elements): allocate on the stack with `stackalloc double[len]`.
2. Larger or unbounded lengths: rent from `ArrayPool<double>.Shared.Rent(len)` and return the exact rented array inside `finally` (never `Clear` unless holding references or secrets).

### Nested Scratch Scopes With `Glacier.Vision 2.0.0` `VisionArena`

For multi-stage image pipelines (such as Canny hysteresis or Lucas-Kanade optical flow), even `ArrayPool<T>.Shared` bucket lookups add bookkeeping per stage. `VisionArena.ThreadShared` hands out 64-byte-aligned `Span<T>` and `ImageView<T>` slices from an unmanaged slab and rewinds the bump offset on scope disposal:

```csharp
using Glacier.Vision.Core;

using (var scope = VisionArena.ThreadShared.EnterScope())
{
    ImageView<byte> scratch = VisionArena.ThreadShared.AllocateView<byte>(640, 480, clear: false);
    scratch.GetRow(0).Fill(255);
} // Offset rewinds deterministically; 0 B managed heap allocation
```

### Probing Steady-State Allocations in `Glacier.Sci.Demo`

Notice how `Glacier.Sci/samples/Glacier.Sci.Demo/Program.cs` warms up the JIT **before** measuring `GC.GetAllocatedBytesForCurrentThread()`:

```csharp
// Warm up JIT before checking steady-state allocations
DigitalFilters.FiltFilt(noisy, sos, clean);
double mean = DescriptiveStats.Mean(clean);
double std = DescriptiveStats.StdDev(clean);
Array.Copy(clean, fftReal, n);
Fft.Forward(fftReal, fftImag);

long beforeBytes = GC.GetAllocatedBytesForCurrentThread();
double steadyMean = DescriptiveStats.Mean(clean);
double steadyStd = DescriptiveStats.StdDev(clean);
Array.Clear(fftImag);
Array.Copy(clean, fftReal, n);
Fft.Forward(fftReal, fftImag);
long steadyAlloc = GC.GetAllocatedBytesForCurrentThread() - beforeBytes;
```

Run the demo and the `Glacier.Sci` benchmarks from the repository root:

```powershell
dotnet run -c Release --project Glacier.Sci/samples/Glacier.Sci.Demo/Glacier.Sci.Demo.csproj
dotnet run -c Release --project Glacier.Sci/benchmarks/Glacier.Sci.Benchmarks/Glacier.Sci.Benchmarks.csproj -- --job short --filter *Stats*
```

Expected demo output:

```text
Filtered signal: Mean=0.01397, StdDev=0.70646
Steady-state Stats + Radix-2 FFT alloc: 0 B
Welch t-test: t=-12.011, p=5.64E-007, df=9.31
```

### Writing an xUnit `0 B` Steady-State Guard

In xUnit, parallel test workers or async `await` hops can move execution onto another thread pool worker, invalidating `GetAllocatedBytesForCurrentThread()`. Keep steady-state probes synchronous on a single thread and wrap only the post-warmup steady-state loop:

```csharp
[Fact]
public void DescriptiveStats_And_Fft_AllocateZeroBytesInSteadyState()
{
    const int n = 1024;
    double[] real = new double[n];
    double[] imag = new double[n];
    for (int i = 0; i < n; i++) real[i] = Math.Sin(i * 0.05);

    // 1. JIT + TieredPGO warm-up outside measurement
    _ = DescriptiveStats.Variance(real);
    Fft.Forward(real, imag);

    // 2. Synchronous single-thread measurement
    long start = GC.GetAllocatedBytesForCurrentThread();
    double v = DescriptiveStats.Variance(real);
    Array.Clear(imag);
    Fft.Forward(real, imag);
    long allocated = GC.GetAllocatedBytesForCurrentThread() - start;

    Assert.True(double.IsFinite(v));
    Assert.Equal(0L, allocated);
}
```

---

## Common Pitfalls & Debugging

1. **Measuring before JIT compilation finishes:** Measuring the very first call captures Tiered Compilation metadata, static constructor initialization, or `ArrayPool` bucket creation (`> 0 B`). Always execute at least one warm-up pass outside the measurement block.
2. **Crossing an `await` inside `GetAllocatedBytesForCurrentThread()`:** `await` resumes on a different thread pool thread after yielding, making `after - before` negative or wildly inflated. Keep the probed section synchronous or measure inside a dedicated `Thread`.
3. **Boxing `Span<T>` or capturing locals in a lambda:** Lambdas or LINQ queries inside a hot path allocate closure objects and enumerators (`24–88 B` per call). Replace LINQ with `for` loops over `ReadOnlySpan<T>`.
4. **Leaking `ArrayPool<T>.Shared` rentals on exceptions:** Always place `ArrayPool<T>.Shared.Return(rented)` inside a `try { ... } finally { ... }` block so validation or arithmetic exceptions never exhaust pool buckets.

---

## Hands-On Exercise

Write a reusable method `NormalizeInPlacePooled(Span<double> values)` that subtracts `DescriptiveStats.Mean(values)` and divides by `DescriptiveStats.StdDev(values)` using `0 B` in steady state, handling any `values.Length` cleanly (no heap array allocated inside the method even if a temporary scratch copy is requested).

<details>
<summary>Worked Solution</summary>

```csharp
using System;
using System.Buffers;
using Glacier.Sci.Stats;

static void NormalizeInPlacePooled(Span<double> values)
{
    if (values.Length < 2)
        throw new ArgumentException("Need at least two elements for sample StdDev.", nameof(values));

    double mean = DescriptiveStats.Mean(values);
    double std = DescriptiveStats.StdDev(values);
    if (std == 0.0) return;

    double invStd = 1.0 / std;
    double[]? rented = values.Length > 256 ? ArrayPool<double>.Shared.Rent(values.Length) : null;
    Span<double> scratch = rented is null
        ? stackalloc double[values.Length]
        : rented.AsSpan(0, values.Length);

    try
    {
        values.CopyTo(scratch);
        for (int i = 0; i < values.Length; i++)
        {
            values[i] = (scratch[i] - mean) * invStd;
        }
    }
    finally
    {
        if (rented is not null)
            ArrayPool<double>.Shared.Return(rented);
    }
}
```

</details>

---

## Self-Check

1. Why does `Glacier.Sci` warm up `DigitalFilters.FiltFilt`, `DescriptiveStats`, and `Fft.Forward` before reading `GC.GetAllocatedBytesForCurrentThread()`?
<details>
<summary>Answer</summary>
First-call JIT compilation, static initializer execution, and initial `ArrayPool<T>.Shared` bucket allocations occur once per process/thread; warming up isolates steady-state hot-path allocations.
</details>

2. What happens if an xUnit `0 B` allocation check uses `await Task.Yield()` between the `before` and `after` readings?
<details>
<summary>Answer</summary>
`GC.GetAllocatedBytesForCurrentThread()` tracks only the calling OS thread; resuming on another thread pool thread after `await` compares two unrelated thread counters.
</details>

3. When choosing between `stackalloc` and `ArrayPool<T>.Shared.Rent`, what threshold keeps stack frames safe?
<details>
<summary>Answer</summary>
Keep `stackalloc` bounded to small fixed limits (such as `<= 256` `double`s, `<= 2 KB` or `<= 4 KB`) and route larger sizes through `ArrayPool<T>.Shared` inside `try/finally` to prevent stack overflow.
</details>

---

**Previous:** [Track 3 Overview](../track_03_zero_alloc_gpu.md) | **Track:** [Track 3: Zero-Alloc & GPU Systems](../track_03_zero_alloc_gpu.md) | **Next:** [Module 2: SIMD Kernels & Tail Parity](module-02.md)
