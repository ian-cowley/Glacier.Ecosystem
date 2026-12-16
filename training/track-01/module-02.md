# Module 2: Signal Processing, FFT & Statistics

**Track:** [Track 1: Python to Glacier](../track_01_python_to_glacier.md) · **Module:** 2 of 4 · **Estimated Time:** 60–90 minutes  
**Packages:** [`Glacier.Sci`](https://github.com/ian-cowley/Glacier.Sci) (`Glacier.Sci.Signal`, `Glacier.Sci.Stats`), [`Glacier.Plot`](https://github.com/ian-cowley/Glacier.Plot) (`v2.0.0`), [`Glacier.Formats`](https://github.com/ian-cowley/Glacier.Formats) (`v2.0.0`)  
**Companion Lab & Demo:** [`labs/02_sci_fft_and_stats_lab.glnb`](../labs/02_sci_fft_and_stats_lab.glnb) · `Glacier.Sci/samples/Glacier.Sci.Demo`

---

## 1. Why This Matters

In Python, filtering sensor telemetry and running spectral analysis means calling `scipy.signal.butter`, `scipy.signal.filtfilt`, `numpy.fft.fft`, and `scipy.stats.ttest_ind`. Each call allocates new NumPy `ndarray` buffers on the heap, crosses CPython FFI wrappers, and gives the garbage collector plenty of excuses to pause right in the middle of a real-time loop.

`Glacier.Sci` implements those numerical routines directly in pure C# over caller-owned `Span<double>` buffers. Power-of-2 Radix-2 FFTs, SIMD descriptive statistics, Butterworth biquad filtering (`FiltFilt`), and sparse matrix-vector multiplies hit `0 B` steady-state heap allocation while matching IEEE-754 double-precision reference values. Paired with `Glacier.Plot 2.0.0` (`SignalPlot.UpdateData`, `Figure.Version`, LTTB GPU/SIMD decimation) and `Glacier.Formats 2.0.0`, filtered waveforms go straight to SVG/WebP charts or Parquet v2 archives without leaving unmanaged memory.

---

## 2. Mental Model & Architecture

Every hot-path kernel in `Glacier.Sci` separates scratch storage from input/output views. Callers pass preallocated `Span<double>` or `ReadOnlySpan<double>` arrays; internal multi-pass routines rent temporary work arrays from `ArrayPool<double>.Shared` inside `try/finally` blocks so steady-state iterations allocate zero managed heap bytes. At JIT/AOT compile time, `SimdOps` branches to `Vector512<double>`, `Vector256<double>`, `Vector128<double>`, or unrolled scalar tails.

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
    Signal["Caller double[] / Span<double>\n(Preallocated Input & Output)"] --> Filter["DigitalFilters.FiltFilt\n(4th-Order Butterworth Biquad)"]
    Filter --> Fft["Fft.Forward\n(In-Place Split Real/Imag Radix-2)"]
    Filter --> Stats["DescriptiveStats & HypothesisTests\n(SIMD Mean/Variance + WelchTTest)"]
    Fft --> Peaks["PeakFinder.FindPeaks\n(Height & Distance Filter)"]
    Pool["ArrayPool<double>.Shared\n(0 B Steady-State Scratch)"] -.-> Filter
```

---

## 3. Guided Walkthrough: SciPy Signal Pipeline to `Glacier.Sci`

### Step A: Python SciPy vs. `Glacier.Sci` Zero-Phase Filtering & FFT

In Python, filtering a noisy dual-tone signal and inspecting its spectrum looks like this:

```python
import numpy as np
from scipy import signal, stats

sos = signal.butter(4, 20.0, btype="low", fs=500.0, output="sos")
clean = signal.sosfiltfilt(sos, noisy)
spectrum = np.abs(np.fft.fft(clean))[:len(clean) // 2]
t_stat, p_val = stats.ttest_ind(control, treated, equal_var=False)
```

In `Glacier.Sci`, you preallocate `noisy`, `clean`, `fftReal`, and `fftImag` once, design the second-order sections with `DigitalFilters.ButterworthLowPass`, filter with `DigitalFilters.FiltFilt`, and transform in place with `Fft.Forward`:

```csharp
using Glacier.Sci.Signal;
using Glacier.Sci.Stats;

const int n = 1024;
const double fs = 500.0;

double[] noisy = new double[n];
double[] clean = new double[n];
double[] fftReal = new double[n];
double[] fftImag = new double[n];

for (int i = 0; i < n; i++)
{
    double t = i / fs;
    noisy[i] = Math.Sin(2.0 * Math.PI * 5.0 * t) + 0.35 * Math.Sin(2.0 * Math.PI * 120.0 * t);
}

BiquadSection[] sos = DigitalFilters.ButterworthLowPass(4, cutoffHz: 20.0, sampleRateHz: fs);
DigitalFilters.FiltFilt(noisy, sos, clean);

Array.Copy(clean, fftReal, n);
Fft.Forward(fftReal, fftImag);
```

### Step B: Detecting Spectral Peaks and Running Welch's t-Test

After `Fft.Forward(fftReal, fftImag)`, compute positive-frequency magnitudes (`0 .. n/2 - 1`), locate dominant bins with `PeakFinder.FindPeaks`, and compare two experimental groups with `HypothesisTests.WelchTTest`:

```csharp
double[] mag = new double[n / 2];
for (int k = 0; k < mag.Length; k++)
{
    mag[k] = Math.Sqrt(fftReal[k] * fftReal[k] + fftImag[k] * fftImag[k]);
}

PeakResult[] peaks = PeakFinder.FindPeaks(mag, minHeight: 50.0, minDistance: 5);
double dominantHz = peaks[0].Index * (fs / n);

double[] control = [4.9, 5.1, 5.0, 4.8, 5.2, 5.0];
double[] treated = [6.1, 6.4, 5.9, 6.2, 6.3, 6.0];
HypothesisTestResult welch = HypothesisTests.WelchTTest(control, treated);
```

### Step C: Streaming Live Spectra Into `Glacier.Plot 2.0.0` (`SignalPlot.UpdateData` + `Figure.Version`)

Instead of rebuilding a Matplotlib figure on every sensor frame, `Glacier.Plot 2.0.0` updates `SignalPlot` in place (`UpdateData(ReadOnlySpan<float>)`) and increments `Figure.Version` monotonically so UI shells only re-render when data actually changed:

```csharp
using Glacier.Plot.Core;
using Glacier.Plot.Figures;
using Glacier.Plot.Plottables;

float[] magF32 = new float[mag.Length];
for (int k = 0; k < mag.Length; k++) magF32[k] = (float)mag[k];

using var fig = new Figure { Title = "Filtered Spectrum", Theme = PlotTheme.Dark };
SignalPlot signal = fig.PlotSignal(magF32, xStart: 0f, xStep: (float)(fs / n), label: "Magnitude", color: Colors.Cyan);
long v1 = fig.Version;

// Next sensor frame reuses magF32 in place without allocating a new Plottable
signal.UpdateData(magF32.AsSpan(), xStart: 0f, xStep: (float)(fs / n));
Console.WriteLine($"Plot version advanced: {v1} -> {fig.Version}");
```

### Step D: Proving `0 B` Steady-State Allocation (`Glacier.Sci.Demo`)

In `Glacier.Sci.Demo`, calling `DigitalFilters.FiltFilt`, `DescriptiveStats.Mean`, `DescriptiveStats.StdDev`, and `Fft.Forward` once warms up TieredPGO and `ArrayPool<double>.Shared`. Measuring `GC.GetAllocatedBytesForCurrentThread()` on subsequent calls confirms zero managed allocation:

```powershell
dotnet run --project Glacier.Sci/samples/Glacier.Sci.Demo/Glacier.Sci.Demo.csproj -c Release
```

Expected output:

```text
Filtered signal: Mean=0.01397, StdDev=0.70646
Steady-state Stats + Radix-2 FFT alloc: 0 B
Welch t-test: t=-12.011, p=5.64E-007, df=9.31
```

For full Release timings across all 12 kernels (such as `10.280 us` for `N=1024` Radix-2 FFT and `22.306 us` for `FiltFilt`), run:

```powershell
dotnet run --project Glacier.Sci/benchmarks/Glacier.Sci.Benchmarks/Glacier.Sci.Benchmarks.csproj -c Release -- --quick
```

---

## 4. Common Pitfalls & Debugging

1. **Measuring allocation without a warm-up pass:** Calling `GC.GetAllocatedBytesForCurrentThread()` on the very first invocation captures one-time `ArrayPool` bucket creation or static constructor initialization. Always run at least one warm-up pass before asserting `0 B`.
2. **Forgetting to zero `fftImag` between real-input FFT calls:** `Fft.Forward(real, imag)` modifies both spans in place. Reusing `fftImag` without `Array.Clear(fftImag)` mixes old imaginary phases into the next spectrum.
3. **Passing non-power-of-2 lengths to Radix-2 without expecting Bluestein:** `Fft.Forward` handles arbitrary lengths automatically via Bluestein's algorithm (`71.654 us` at `N=1000`), which is roughly `7x` slower than power-of-2 Radix-2 (`10.280 us` at `N=1024`). Pad buffers to the next power of 2 in tight audio/telemetry loops.
4. **Confusing `cutoffHz` vs. normalized Nyquist frequency:** `DigitalFilters.ButterworthLowPass(order, cutoffHz, sampleRateHz)` takes physical Hz (`sampleRateHz` must exceed `2 * cutoffHz`). Passing a normalized `[0, 1]` fraction when `sampleRateHz` defaults differently produces an over-damped filter.

---

## 5. Hands-On Exercise

Generate a `1024`-sample waveform sampled at `512 Hz` containing a `16 Hz` sine wave (`amplitude = 1.0`) plus `180 Hz` noise (`amplitude = 0.5`). Filter out the `180 Hz` noise with a 4th-order Butterworth low-pass filter at `40 Hz`, run `Fft.Forward`, identify the dominant frequency bin via `PeakFinder.FindPeaks`, and print both the recovered frequency in Hz and the steady-state `GC.GetAllocatedBytesForCurrentThread()` delta for `Fft.Forward` + `DescriptiveStats.Variance`.

<details>
<summary>Worked Solution</summary>

```csharp
using System;
using Glacier.Sci.Signal;
using Glacier.Sci.Stats;

const int n = 1024;
const double fs = 512.0;

double[] raw = new double[n];
double[] clean = new double[n];
double[] real = new double[n];
double[] imag = new double[n];
double[] mag = new double[n / 2];

for (int i = 0; i < n; i++)
{
    double t = i / fs;
    raw[i] = Math.Sin(2.0 * Math.PI * 16.0 * t) + 0.5 * Math.Sin(2.0 * Math.PI * 180.0 * t);
}

BiquadSection[] sos = DigitalFilters.ButterworthLowPass(4, cutoffHz: 40.0, sampleRateHz: fs);
DigitalFilters.FiltFilt(raw, sos, clean);

// Warm up before measuring steady-state allocation
Array.Copy(clean, real, n);
Fft.Forward(real, imag);
_ = DescriptiveStats.Variance(clean);

long b0 = GC.GetAllocatedBytesForCurrentThread();
Array.Clear(imag);
Array.Copy(clean, real, n);
Fft.Forward(real, imag);
double var = DescriptiveStats.Variance(clean);
long allocDelta = GC.GetAllocatedBytesForCurrentThread() - b0;

for (int k = 0; k < mag.Length; k++)
{
    mag[k] = Math.Sqrt(real[k] * real[k] + imag[k] * imag[k]);
}

PeakResult[] peaks = PeakFinder.FindPeaks(mag, minHeight: 100.0, minDistance: 4);
double peakHz = peaks[0].Index * (fs / n);
Console.WriteLine($"Recovered={peakHz:F1} Hz (bin {peaks[0].Index}), Variance={var:F4}, Alloc={allocDelta} B");
```

</details>

---

## 6. Self-Check

1. Why does `Fft.Forward` accept split `Span<double> real` and `Span<double> imag` buffers alongside `Complex` overloads?
<details>
<summary>Answer</summary>
Split real and imaginary spans align contiguously in cache so `Vector512<double>` / `Vector256<double>` butterfly operations load uniform lanes without shuffling interleaved `(re, im)` pairs, and accept real columns directly from `Glacier.Polaris`.
</details>

2. Why does `DigitalFilters.FiltFilt` produce zero phase distortion compared to a single forward biquad pass?
<details>
<summary>Answer</summary>
`FiltFilt` runs the second-order section cascade forward and then backward over edge-reflected padding, canceling the group delay of the IIR filter while doubling roll-off steepness.
</details>

3. When should you pick `HypothesisTests.WelchTTest` over a standard pooled-variance t-test?
<details>
<summary>Answer</summary>
`WelchTTest` does not assume equal population variances or equal sample sizes across the two groups, adjusting degrees of freedom via the Welch-Satterthwaite equation.
</details>

---

**Navigation:** [Previous: Module 1 — DataFrames & Embedded SQL](module-01.md) · [Track 1 Overview](../track_01_python_to_glacier.md) · [Next: Module 3 — Zero-Alloc HTML Scraping & Classical Vision](module-03.md)
