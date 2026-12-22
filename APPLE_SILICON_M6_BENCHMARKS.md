# Apple Silicon M6 Benchmarks (Pass-3 Final)

Measured on `2026-12-22T06:58:42.3155870Z` (`81 / 81` `M6Bench` suite) and `2026-12-22T06:54:15.9877100Z` (cross-machine fleet parity suite) across the Apple Silicon M6 ported repositories (`20` benchmarked backend repositories plus `Glacier.Polaris` and `Glacier.Compute`). All **81 / 81** benchmarks completed in `Release` mode with `0` warnings, `0` errors, and `0` `N/A` fallbacks.

See [CATALOG.md](CATALOG.md) and [ARCHITECTURE.md](ARCHITECTURE.md) for tier placement and multi-vendor GPU architecture.

![Apple Silicon M6 Pass-3 Roofline Speedups](assets/m6-pass3-speedups.svg)

---

## Hardware and Runtime Profile

| Property | Measured Value |
| :--- | :--- |
| **SoC / CPU** | `Apple M6` — 12 cores (2 Super + 4 Performance + 6 Efficiency) |
| **GPU** | `Apple M6` (12 GPU cores, `Apple Silicon M6 (Apple11)`) |
| **GPU Family / API** | `MTLGPUFamilyApple11` (`SupportsApple11=True`, `SupportsMetal4=True`) |
| **Unified Memory** | `32 GiB` physical (`24.96 GiB` `recommendedMaxWorkingSetSize`, `hasUnifiedMemory=True`) |
| **OS / Kernel** | `macOS 27.3.0` (Build `26C62`, Darwin `27.3.0 (RELEASE_ARM64_T8152)`) |
| **Runtime / Arch** | `.NET 10.0.16` (`Arm64`, SDKs `10.0.405` / `11.0.101`, page size `16384` B, cache line `128` B) |
| **ARM64 Intrinsics** | `AdvSimd=True`, `AdvSimd.Arm64=True`, `Aes.Arm64=True` (+ `PMULL`), `Sha256.Arm64=True`, `Dp.Arm64=True` |

---

## Cross-Machine Fleet Leaderboard (One Line Per Machine)

All values below come from physical `Release` executions across the 5-machine hardware fleet (`19.3–19.7 GiB` free UMA headroom on M6). Lower is better for latency (`ms`); higher is better for throughput (`GB/s`, `GFLOPS`, `TFLOPS`, `M/s`).

| Machine | GPU Backend | GPU GEMM `1024³` FP32 | CPU GEMM `1024³` | AES-256-GCM 1 MB (Enc / Dec) | Sum 10M `Int64` | Filter 10M `Int64` | KMeans Fit (`50k×10`) | KMeans Predict | KDE (`100k×200`) |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Apple M6** *(12C ARM64, 32 GiB UMA, macOS 27.3)* | Metal 4 (`Apple11`) | `3.55 TFLOPS` (`0.605 ms`) | `566.1 GFLOPS` (`3.79 ms`) | **`42.26 / 32.80 GB/s`** | **`0.530 ms`** | **`1.18 ms`** | **`5.24 ms`** | **`383.4 M/s`** (`0.130 ms`) | `1.40 ms` |
| **Host Laptop** *(HX 370 12C/24T, 32 GB, Win11)* | RTX 4060 (CUDA / D3D12) + 890M | **`7.69 TFLOPS`** CUDA (`0.279 ms`) | **`621.5 GFLOPS`** (`3.46 ms`) | `6.73 / 5.51 GB/s` | `1.19 ms` | `2.02 ms` | `8.87 ms` | `109.9 M/s` (`0.46 ms`) | `1.45 ms` |
| **EVO-X1 Fedora** *(HX 370 12C/24T, 48 GB, Linux)* | Radeon 890M (HIP / RADV) | `3.61 TFLOPS` HIP (`0.595 ms`)* | `492.2 GFLOPS` (`4.36 ms`) | `6.49 / 5.57 GB/s` | `1.22 ms` | `1.84 ms` | `13.61 ms` | `82.0 M/s` (`0.61 ms`) | **`1.29 ms`** |
| **Beast** *(R5 5500 6C/12T, 64 GB DDR4, Win11)* | RTX 3060 12 GB (D3D12) | `3.56 TFLOPS` D3D12 (`0.603 ms`) | `231.7 GFLOPS` (`9.27 ms`) | `3.15 / 3.34 GB/s` | `1.89 ms` | `3.50 ms` | `7.83 ms` | `94.2 M/s` (`0.53 ms`) | `3.53 ms` |
| **MinisForum64** *(6900HX 8C/16T, 64 GB DDR5, Win11)* | Radeon 680M (D3D12) | `1.20 TFLOPS` D3D12 (`1.785 ms`) | `283.4 GFLOPS` (`7.58 ms`) | `3.71 / 3.99 GB/s` | `1.64 ms` | `2.74 ms` | `6.57 ms` | `126.0 M/s` (`0.40 ms`) | `2.39 ms` |

*\*EVO-X1 Radeon 890M HIP figure reflects `Glacier.Tensor` padded-LDS `gemm_fp32` on ROCm 7.2 (`3.61 TFLOPS` at `1024³`, `9.36 / 9.40 TFLOPS` FP16/BF16 WMMA at `2048³`, and `0.507 ms` FlashAttention); on Windows 11 `amdhip64_7.dll`, Radeon 890M reaches `2.71 TFLOPS` at `1024³` and `4.04 TFLOPS` at `2048³`. Apple M6 Metal 4 reaches `4.77 TFLOPS` FP32 (`2048³`), `16.63–16.87 TFLOPS` FP16/BF16 (`2048³`), and `19.34 TFLOPS` FP16 (`4096³`).*

Apple M6 leads the 5-machine fleet in **5 of 8 columns**: 1 MB AES-256-GCM (**`42.26 / 32.80 GB/s`**, **`6.28x`** faster than #2 and rising to **`61.89 / 43.98 GB/s`** SI across 10 workers on `16 MiB`), 10M-row `Int64` Sum (`0.530 ms`, min `0.494 ms`), 10M-row `Int64` Filter (`1.18 ms`, min `1.07 ms`, **`1.56x`** faster than #2), `KMeans.Fit` (`5.24 ms`), and `KMeans.Predict` (`383.4 M/s`, peak `410.8 M/s`, **`3.04x`** faster than #2).

---

## End-to-End Local LLM Inference (`Qwen2MetalModel` Batched Metal 4 vs RTX 4060 CUDA)

Measured on `Glacier-Grandmaster-4B-Q4_K_M.gguf` (`Qwen3-4B-Instruct-2507`, `qwen3` architecture, `36` layers, `Q4_K` blocks + tied `Q6_K` `token_embd`/LM head, `2.37 GB`) using a standard C# `LruCache<TKey, TValue>` developer prompt (`67` prompt tokens, `128` generated tokens, `--ctx 4096 --temp 0 -n 128`, FP16 KV cache):

| Platform & Engine | Cold / Warm Load | First Token (`TTFT`) | Prompt `tok/s` | Typing Speed (`tok/s`) | 128-Tok Time to Complete | Sustained Memory Bandwidth & Parity |
| :--- | :---: | ---: | ---: | ---: | ---: | :--- |
| **Apple M6 Mac Mini — Metal 4 GPU** *(`Apple11`, 12 GPU cores, Zero-Copy UMA)* | `700 / 264 ms` | **`237.3 ms`** | **`282.37 tok/s`** | **`45.56 tok/s`** | **`3.05 s`** | **`107.7 GB/s`** (`80.5%` of `133.8 GB/s` M6 UMA roofline); **`36.5x`** faster TTFT, **`10.2x`** faster decode, **`12.3x`** faster completion vs M6 CPU |
| **Apple M6 Mac Mini — ARM64 CPU NEON** *(12 threads, `--engine cpu`)* | `48 / 47 ms` | `8,663.7 ms` | `7.73 tok/s` | `4.46 tok/s` | `37.37 s` | **100% character-for-character greedy token parity** across all `128` tokens vs M6 Metal 4 |
| **Win11 Host Laptop — RTX 4060 Laptop GPU** *(8 GB GDDR6, CUDA SASS)* | `2,778 / 940 ms` | **`56.0 ms`** | **`1,196.56 tok/s`** | **`85.93 tok/s`** | **`1.55 s`** | **`203.1 GB/s`** (`79.3%` of `256 GB/s` GDDR6 peak) |

Encoding all ~325 transformer dispatches plus device `argmax_f32` into a single `MTLCommandBuffer` (`MetalContext.BeginBatch` / `EndBatchAndWait`) reduced 200-dispatch round-trip overhead **`8.0x`** (`26.64 ms` -> **`3.34 ms`**, `133.2` -> **`16.7 us/dispatch`**), lifting `Qwen2MetalModel` to `80.5%` of Apple M6's measured UMA bandwidth ceiling.

---

## Methodology

Release console harnesses (`M6Bench.csproj` and `M6FleetBench.csproj`, `<Optimize>true</Optimize>`, `0` warnings) ran under a serialized host lock (`/tmp/glacier_m6_test.lock`), `DOTNET_GCHeapHardLimit=0x180000000` (`6 GiB` managed heap cap), and `-m:4`.

Each case ran warmup iterations followed by timed steady-state iterations using `Stopwatch` wall-clock time, recording **median**, **mean**, and **p95** latency plus **vs Base** speedup relative to the initial `2026-12-21` M6 port baseline. Resident Metal 4 benchmarks allocate `MTLResourceStorageModeShared` UMA buffers outside the timed loop so measurements capture Objective-C dispatch, GPU execution, and synchronization. Span-based wrappers (`Glacier.Game` span variants, `Glacier.Plot`, and `Glacier.Codec` batch hashing) include host-to-UMA staging in the timed path.

---

## 1. Metal 4 GPU Backends (12 Repositories, 45 Benchmarks)

| Repo | Version | Benchmark | Shape | Warmup/Iters | Median (ms) | Mean (ms) | p95 (ms) | Primary | Secondary | vs Base | Notes |
| :--- | :---: | :--- | :--- | :---: | ---: | ---: | ---: | ---: | ---: | ---: | :--- |
| `Glacier.Gpu` | `2.1.0` | `dispatch_latency_vector_add` | `N=4096, 500 dispatches` | 1/5 | 53.7793 | 55.5973 | 62.8211 | **107.56 us/dispatch** | — | 0.84x | Back-to-back commit+wait round-trip |
| `Glacier.Gpu` | `2.1.0` | `vector_add_fp32_uma` | `64 MiB/vec (192 MiB total)` | 5/30 | 1.5052 | 1.5058 | 1.5555 | **133.75 GB/s** | — | 1.05x | Zero-copy `MTLStorageModeShared` |
| `Glacier.Tensor` | `2.1.0` | `gemm_fp32` | `1024x1024x1024` | 5/30 | 0.6051 | 0.6044 | 0.6204 | **3,548.97 GFLOPS** | 3.549 TFLOPS | **3.26x** | Zero-copy 16 KiB UMA + `simdgroup_matrix` (`4.77 TF` @ `2048³`) |
| `Glacier.Tensor` | `2.1.0` | `gemm_fp16` | `2048x2048x2048` | 5/25 | 1.0331 | 1.0362 | 1.0752 | **16.629 TFLOPS** | 16,629.43 GFLOPS | **8.47x** | Metal 4 `matmul2d` Neural Accel (`16.87 TF` res, `19.34 TF` @ `4096³`) |
| `Glacier.Tensor` | `2.1.0` | `flash_attention_f32` | `B=1,H=8,S=512,D=64` | 5/25 | 0.9015 | 0.9259 | 1.0591 | **595.53 GFLOPS** | 0.90 ms | **6.13x** | Zero-copy 16 KiB `FlashAttentionKernels.Forward` (Metal) |
| `Glacier.Inference` | `1.16.0` | `matvec_fp16` | `4096x4096` | 5/40 | 0.3633 | 0.3659 | 0.3919 | **92.45 GB/s** | 363.30 us | **1.11x** | Warm UMA resident |
| `Glacier.Inference` | `1.16.0` | `matvec_q8_0` | `4096x4096` | 5/40 | 0.2536 | 0.2551 | 0.2869 | **70.42 GB/s** | 253.60 us | **1.21x** | Warm UMA resident (34B/32-elem block) |
| `Glacier.Inference` | `1.16.0` | `matvec_q4_k` | `4096x4096` | 5/40 | 0.1852 | 0.1910 | 0.1916 | **51.12 GB/s** | 185.25 us | **1.30x** | Warm UMA resident (packed 128B/simdgroup `uint` loads) |
| `Glacier.Inference` | `1.16.0` | `gemm_f16_simdgroup_f32` | `512x512x512` | 5/40 | 0.1978 | 0.1964 | 0.2154 | **1.357 TFLOPS** | 197.75 us | **1.27x** | Warm UMA resident |
| `Glacier.Inference` | `1.16.0` | `rmsnorm_f32` | `16x4096` | 5/50 | 0.1095 | 0.1125 | 0.1414 | **4.935 GB/s** | 109.55 us | 1.06x | Warm UMA resident |
| `Glacier.Inference` | `1.16.0` | `gqa_decode_attention_f32` | `H_q=32,H_kv=8,D=128,seq=512` | 5/40 | 0.1417 | 0.1443 | 0.1693 | **29.82 GB/s** | 141.75 us | **6.31x** | Warm UMA resident (`simd_sum` Flash-Decoding) |
| `Glacier.Vector` | `2.1.0` | `dot_scan_fp32_public` | `N=32768,D=128` | 5/30 | 0.1986 | 0.2018 | 0.2193 | **165.04 M vec/s** | 84.50 GB/s | **1.15x** | Cached UMA `ScanChunkGpu` (auto split-K) |
| `Glacier.Vector` | `2.1.0` | `dot_scan_splitk_fp32` | `N=32768,D=128` | 5/30 | 0.2046 | 0.2030 | 0.2184 | **160.20 M vec/s** | 82.02 GB/s | **1.12x** | Cached UMA split-K=true |
| `Glacier.Vector` | `2.1.0` | `dot_scan_nosplitk_fp32` | `N=32768,D=128` | 5/30 | 0.2362 | 0.2338 | 0.2626 | **138.70 M vec/s** | 71.01 GB/s | 1.01x | Cached UMA split-K=false |
| `Glacier.Vector` | `2.1.0` | `l2_scan_fp32` | `N=32768,D=128` | 5/30 | 0.2162 | 0.2121 | 0.2238 | **151.53 M vec/s** | 77.58 GB/s | 1.02x | Cached UMA L2 split-K=true |
| `Glacier.Vector` | `2.1.0` | `int8_dot_scan` | `N=32768,D=128` | 5/30 | 0.1593 | 0.1515 | 0.1670 | **205.76 M vec/s** | 26.34 GB/s | 1.01x | Cached UMA INT8 |
| `Glacier.Plot` | `2.1.0` | `minmax_decimate_fp32` | `1M pts -> 2000 px` | 5/30 | 0.2923 | 0.2913 | 0.2957 | **3,421.14 M pts/s** | 27.37 GB/s | 1.00x | — |
| `Glacier.Plot` | `2.1.0` | `transform_coords_fp32` | `1M pts` | 5/30 | 0.4725 | 0.4729 | 0.4808 | **2,116.40 M pts/s** | 33.86 GB/s | 1.03x | — |
| `Glacier.Plot` | `2.1.0` | `lttb_bucket_averages_fp32` | `1M pts -> 2000 buckets` | 5/30 | 0.2992 | 0.2996 | 0.3062 | **3,342.80 M pts/s** | 26.74 GB/s | 1.00x | — |
| `Glacier.Plot` | `2.1.0` | `kde_evaluate_fp32` | `10K samples x 512 grid` | 5/30 | 0.5992 | 0.5899 | 0.6198 | **8,544.73 M evals/s** | 0.60 ms | 1.02x | — |
| `Glacier.Onnx` | `2.1.0` | `onnx_gemm` | `512x512x512` | 5/30 | 0.1979 | 0.1980 | 0.2031 | **1,356.42 GFLOPS** | 0.20 ms | **2.28x** | Warm `MetalKernelExecutor` (`simdgroup_matrix`) |
| `Glacier.Onnx` | `2.1.0` | `onnx_conv2d` | `N=1,C=64->64,56x56,3x3` | 5/30 | 0.3331 | 0.3795 | 0.4754 | **694.12 GFLOPS** | 0.33 ms | **3.36x** | Warm `MetalKernelExecutor` (tiled Conv2D) |
| `Glacier.Onnx` | `2.1.0` | `onnx_rmsnorm` | `16x4096` | 5/40 | 0.1300 | 0.1302 | 0.1355 | **4.157 GB/s** | 130.05 us | 0.94x | Warm `MetalKernelExecutor` |
| `Glacier.Onnx` | `2.1.0` | `onnx_attention_sdpa` | `B=1,H=8,S=256,D=64 (causal)` | 5/30 | 0.2716 | 0.3170 | 0.4020 | **494.27 GFLOPS** | 0.27 ms | **1.94x** | Warm `MetalKernelExecutor` |
| `Glacier.Tune` | `1.10.0` | `gemm_f32_batch` | `B=8,K=1024,M=1024` | 5/30 | 0.1391 | 0.1446 | 0.2314 | **120.66 GFLOPS** | 139.05 us | **1.32x** | — |
| `Glacier.Tune` | `1.10.0` | `gemm_q4_k_bwd` | `B=8,K=1024,M=1024` | 5/30 | 0.2792 | 0.3024 | 0.4864 | **60.09 GFLOPS** | 279.20 us | **1.37x** | — |
| `Glacier.Tune` | `1.10.0` | `gemm_q8_0_bwd` | `B=8,K=1024,M=1024` | 5/30 | 0.2838 | 0.2847 | 0.3228 | **59.13 GFLOPS** | 283.75 us | 1.01x | — |
| `Glacier.Tune` | `1.10.0` | `rmsnorm_bwd` | `B=8,D=2048` | 5/40 | 0.1101 | 0.1222 | 0.1592 | **1.859 GB/s** | 110.15 us | **1.14x** | — |
| `Glacier.Tune` | `1.10.0` | `lora_proj_lr` | `B=8,D=2048,R=16` | 5/40 | 0.1002 | 0.1053 | 0.1279 | **5.235 GFLOPS** | 100.15 us | **1.20x** | — |
| `Glacier.Tune` | `1.10.0` | `ce_tile_stats` | `B=8,V=2048` | 5/40 | 0.1080 | 0.1144 | 0.1517 | **0.607 GB/s** | 107.95 us | 1.03x | — |
| `Glacier.Vision` | `2.1.0` | `vision_rgb24_to_gray8` | `1920x1080` | 5/30 | 0.1384 | 0.1587 | 0.1670 | **14,988.1 MP/s** | 0.14 ms | 1.05x | — |
| `Glacier.Vision` | `2.1.0` | `vision_resize_bilinear_u8` | `1920x1080 -> 1920x1080` | 5/30 | 0.1450 | 0.1495 | 0.1748 | **14,300.7 MP/s** | 0.14 ms | 1.09x | — |
| `Glacier.Vision` | `2.1.0` | `vision_gaussian_blur_u8` | `1920x1080 (r=2)` | 5/30 | 0.4750 | 0.5002 | 0.5666 | **4,365.47 MP/s** | 0.47 ms | 0.99x | — |
| `Glacier.Vision` | `2.1.0` | `vision_sobel_u8` | `1920x1080` | 5/30 | 0.1482 | 0.1554 | 0.2105 | **13,996.6 MP/s** | 0.15 ms | 1.05x | — |
| `Glacier.Vision` | `2.1.0` | `vision_fused_preprocess_nchw` | `1920x1080 -> NCHW float` | 5/30 | 0.3735 | 0.4037 | 0.5421 | **5,552.55 MP/s** | 0.37 ms | 1.04x | — |
| `Glacier.Codec` | `1.8.0` | `blake3_batch_metal` | `262144 x 64B (16 MiB)` | 5/25 | 0.7389 | 0.8162 | 1.0392 | **354.78 MH/s** | 22.71 GB/s | 1.02x | — |
| `Glacier.Codec` | `1.8.0` | `sha256_batch_metal` | `262144 x 64B (16 MiB)` | 5/25 | 1.0172 | 1.0379 | 1.1636 | **257.71 MH/s** | 16.49 GB/s | 1.00x | — |
| `Glacier.ML` | `2.1.0` | `kmeans_assign_fp32` | `N=65536,K=32,D=64` | 5/25 | 0.5147 | 0.7224 | 1.4584 | **127.33 M pts/s** | 32.60 GB/s | **1.15x** | — |
| `Glacier.ML` | `2.1.0` | `kmeans_reduce_fp32` | `N=65536,K=32,D=64` | 5/25 | 0.5358 | 0.5444 | 0.6100 | **122.31 M pts/s** | 31.31 GB/s | **1.88x** | — |
| `Glacier.ML` | `2.1.0` | `gbdt_hist_fp32` | `N=65536,bins=256` | 5/30 | 0.1299 | 0.1302 | 0.1506 | **504.51 M rows/s** | 6.559 GB/s | 0.99x | — |
| `Glacier.ML` | `2.1.0` | `knn_dist_sq_fp32` | `Nq=256,Nc=65536,D=64` | 3/20 | 8.0188 | 8.1192 | 8.8539 | **2,092.24 M pairs/s** | 267.81 GFLOPS | **1.39x** | `Nq=256` to avoid 16 GiB full matrix |
| `Glacier.Game` | `2.1.0` | `simulate_particles_2d_span` | `N=262144` | 5/30 | 0.5896 | 0.5973 | 0.6709 | **444.61 M particles/s** | 0.59 ms | 0.74x | Includes span copy into/out of UMA |
| `Glacier.Game` | `2.1.0` | `simulate_particles_2d_resident` | `N=262144` | 5/30 | 0.1583 | 0.1591 | 0.1870 | **1,655.47 M particles/s** | 0.16 ms | 0.95x | Zero-copy resident `MTLBuffer` |
| `Glacier.Game` | `2.1.0` | `simulate_particles_bounded_2d` | `N=262144` | 5/30 | 0.5725 | 0.5930 | 0.6282 | **457.89 M particles/s** | 0.57 ms | 0.75x | Includes span copy into/out of UMA |
| `Glacier.Agent` | `1.12.0` | `sbpl_spawn_teardown` | `/usr/bin/true (10 runs)` | 1/10 | 14.8819 | 14.9443 | 16.4136 | **14.88 ms** | — | 0.91x | `macOS:seatbelt(fs,net)+setpgid+rlimit(core)` |

---

## 2. ARM64 Hardware Crypto (`Glacier.Codec`)

| Repo | Version | Benchmark | Shape | Warmup/Iters | Median (ms) | Mean (ms) | p95 (ms) | Primary | Secondary | vs Base | Notes |
| :--- | :---: | :--- | :--- | :---: | ---: | ---: | ---: | ---: | ---: | ---: | :--- |
| `Glacier.Codec` | `1.8.0` | `aes_256_gcm_encrypt` | `16 MiB` | 5/25 | 0.2711 | 0.2724 | 0.2828 | **59,022.5 MB/s** | 61.89 GB/s | **388.13x** | Stitched `Aes.Arm64` + 2-`PMULL` GHASH (10-worker `64 KiB` dynamic tiles) |
| `Glacier.Codec` | `1.8.0` | `aes_256_gcm_decrypt` | `16 MiB` | 5/25 | 0.3815 | 0.4048 | 0.5190 | **41,944.3 MB/s** | 43.98 GB/s | **275.60x** | Zero-sleep `Claimed`-spin + 2-`PMULL` GHASH (`Output == null` Phase 1) |

---

## 3. ARM64 NEON CPU (`AdvSimd.Arm64`) Backends (8 Repositories, 34 Benchmarks)

| Repo | Version | Benchmark | Shape | Warmup/Iters | Median (ms) | Mean (ms) | p95 (ms) | Primary | Secondary | vs Scalar | vs Base | Notes |
| :--- | :---: | :--- | :--- | :---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :--- |
| `Glacier.Quant` | `1.7.0` | `hadamard_sylvester_256` | `65536 floats (256x256)` | 5/40 | 0.0122 | 0.0120 | 0.0122 | **21.49 GB/s** | 0.09 scalar ms | 7.75x | 1.00x | — |
| `Glacier.Quant` | `1.7.0` | `htq2_gemv_soa` | `1024x1024 (1T)` | 5/40 | 0.0668 | 0.0674 | 0.0717 | **31.39 GFLOPS** | 4.415 GB/s | 3.22x | 1.00x | `GemvHtq2SoaAvx2` dispatches to `AdvSimd` on ARM64 |
| `Glacier.Quant` | `1.7.0` | `htq3_gemv_soa` | `1024x1024 (1T)` | 5/40 | 0.0974 | 0.0969 | 0.1010 | **21.52 GFLOPS** | 4.371 GB/s | 3.62x | 0.96x | `GemvHtq3SoaAvx2` dispatches to `AdvSimd` on ARM64 |
| `Glacier.Quant` | `1.7.0` | `q8_0_quantize` | `N=65536` | 5/40 | 0.0172 | 0.0172 | 0.0173 | **15.24 GB/s** | — | 5.24x | 0.97x | — |
| `Glacier.Quant` | `1.7.0` | `q8_0_dequantize` | `N=65536` | 5/40 | 0.0042 | 0.0042 | 0.0042 | **62.42 GB/s** | — | 5.59x | **1.12x** | — |
| `Glacier.Quant` | `1.7.0` | `q4_k_quantize` | `N=65536` | 5/40 | 0.0293 | 0.0297 | 0.0302 | **8.947 GB/s** | — | 3.85x | 0.96x | — |
| `Glacier.Quant` | `1.7.0` | `q4_k_dequantize` | `N=65536` | 5/40 | 0.0046 | 0.0046 | 0.0046 | **56.99 GB/s** | — | 4.66x | 1.00x | — |
| `Glacier.Quant` | `1.7.0` | `fp8_e4m3_quantize` | `N=65536` | 5/40 | 0.0363 | 0.0365 | 0.0364 | **7.222 GB/s** | — | 5.93x | 1.09x | Vectorized `AdvSimd` FP8 E4M3 |
| `Glacier.Quant` | `1.7.0` | `fp8_e4m3_dequantize` | `N=65536` | 5/40 | 0.0160 | 0.0164 | 0.0163 | **16.38 GB/s** | — | 1.53x | **1.12x** | — |
| `Glacier.Quant` | `1.7.0` | `nariq_dot_tile_row` | `4096 x 16` | 5/40 | 0.0127 | 0.0127 | 0.0145 | **322.52 M rows/s** | 10.32 GFLOPS | 3.08x | 1.01x | — |
| `Glacier.Formats` | `2.1.0` | `parquet_bloom_filter_check` | `100K lookups` | 5/40 | 0.1022 | 0.1033 | 0.1075 | **978.95 M checks/s** | 0.10 ms | — | 1.01x | — |
| `Glacier.Formats` | `2.1.0` | `bit_unpack_4bit` | `N=1048576` | 5/40 | 0.1490 | 0.1504 | 0.1555 | **28.15 GB/s (out)** | 3.52 GB/s (in) | — | 1.00x | — |
| `Glacier.Formats` | `2.1.0` | `bit_unpack_8bit` | `N=1048576` | 5/40 | 0.0509 | 0.0508 | 0.0527 | **82.40 GB/s (out)** | 20.60 GB/s (in) | — | 1.00x | — |
| `Glacier.Formats` | `2.1.0` | `bit_unpack_16bit` | `N=1048576` | 5/40 | 0.0541 | 0.0546 | 0.0552 | **77.53 GB/s (out)** | 38.76 GB/s (in) | — | 0.95x | — |
| `Glacier.Formats` | `2.1.0` | `byte_stream_split_encode_f32` | `4 MiB` | 5/40 | 0.0885 | 0.0896 | 0.0952 | **47.42 GB/s** | — | — | **1.17x** | — |
| `Glacier.Formats` | `2.1.0` | `byte_stream_split_decode_f32` | `4 MiB` | 5/40 | 0.0690 | 0.0694 | 0.0735 | **60.79 GB/s** | — | — | 0.98x | — |
| `Glacier.Storage` | `1.3.0` | `fastlanes_unpack16_u32` | `1M elems (8-bit)` | 5/40 | 0.0160 | 0.0249 | 0.0184 | **261.33 GB/s (out)** | — | 2.86x | 0.94x | L1-hot single 1 KiB tile reused 1024x |
| `Glacier.Storage` | `1.3.0` | `fastlanes_unpack8_u64` | `1M elems (12-bit)` | 5/40 | 0.0140 | 0.0213 | 0.0152 | **599.19 GB/s (out)** | — | 2.06x | 0.95x | L1-hot single 1 KiB tile reused 1024x |
| `Glacier.Graphics` | `2.1.0` | `jpeg_aan_fdct_8x8` | `16384 blocks` | 5/40 | 0.2282 | 0.2280 | 0.2374 | **71.80 M blocks/s** | 0.23 ms | — | 0.99x | — |
| `Glacier.Graphics` | `2.1.0` | `jpeg_aan_idct_8x8` | `16384 blocks` | 5/40 | 0.2452 | 0.2429 | 0.2462 | **66.81 M blocks/s** | 0.25 ms | — | 0.98x | — |
| `Glacier.Graphics` | `2.1.0` | `png_apply_paeth` | `1920x1080 RGBA` | 5/30 | 1.0894 | 1.0885 | 1.1175 | **7.614 GB/s** | — | — | 0.96x | — |
| `Glacier.Graphics` | `2.1.0` | `png_reconstruct_up` | `1920x1080 RGBA` | 5/30 | 0.2424 | 0.2431 | 0.2643 | **34.22 GB/s** | — | — | 0.96x | — |
| `Glacier.Graphics` | `2.1.0` | `subgroup_exclusive_add_32` | `4 MiB uint32` | 5/40 | 0.1096 | 0.1103 | 0.1228 | **38.25 GB/s** | — | 3.50x | 0.96x | — |
| `Glacier.Media` | `1.3.0` | `convert_rgb_to_bgr_row` | `1920x1080` | 5/40 | 0.0790 | 0.0872 | 0.0825 | **26,248.1 MP/s** | 78.74 GB/s | — | 0.96x | — |
| `Glacier.Media` | `1.3.0` | `rgb_to_yuv420p` | `1920x1080` | 5/30 | 0.8317 | 0.8268 | 0.8448 | **2,493.36 MP/s** | 7.480 GB/s | — | **2.86x** | Vectorized NEON BT.601 luma/chroma |
| `Glacier.Media` | `1.3.0` | `png_select_apply_best_filter` | `1920x1080 RGBA` | 5/25 | 2.6122 | 2.6204 | 2.6436 | **3.175 GB/s** | — | — | **6.89x** | Vectorized NEON filter scoring + encode |
| `Glacier.Media` | `1.3.0` | `png_unfilter_paeth` | `1920x1080 RGBA` | 5/30 | 7.7722 | 7.7942 | 8.1644 | **1.067 GB/s** | — | — | **2.13x** | `ZeroExtendWideningLower` + libpng Paeth identity |
| `Glacier.Cluster` | `1.5.0` | `int8_quantize` | `1M floats (4 MiB FP32)` | 5/40 | 0.1297 | 0.1304 | 0.1325 | **32.34 GB/s (FP32)** | — | — | 0.95x | — |
| `Glacier.Cluster` | `1.5.0` | `int8_dequantize` | `1M floats (4 MiB FP32)` | 5/40 | 0.0556 | 0.0558 | 0.0576 | **75.44 GB/s (FP32)** | — | — | 1.00x | — |
| `Glacier.Cluster` | `1.5.0` | `fp8_quantize` | `1M floats (4 MiB FP32)` | 5/40 | 0.5970 | 0.6001 | 0.6203 | **7.025 GB/s (FP32)** | — | — | **6.87x** | Vectorized `AdvSimd` FP8 E4M3 quantization |
| `Glacier.Cluster` | `1.5.0` | `fp8_dequantize` | `1M floats (4 MiB FP32)` | 5/40 | 0.1660 | 0.1666 | 0.1681 | **25.27 GB/s (FP32)** | — | — | 1.07x | — |
| `Glacier.Clavier` | `1.3.0` | `simd_dot_4096` | `dim=4096 x 1024` | 5/40 | 0.8705 | 0.8737 | 0.8860 | **9.636 GFLOPS** | 38.55 GB/s | — | 1.01x | — |
| `Glacier.Clavier` | `1.3.0` | `simd_sum_of_squares_4096` | `dim=4096 x 1024` | 5/40 | 0.8739 | 0.9013 | 0.9469 | **9.599 GFLOPS** | 19.20 GB/s | — | 0.99x | — |
| `Glacier.Sci` | `1.1.0` | `csr_matrix_multiply` | `4096x4096 (nnz=167936, 1.00%)` | 5/40 | 0.0911 | 0.0913 | 0.0944 | **3.689 GFLOPS** | 23.03 GB/s | — | 0.95x | — |

---

## Pass-3 Roofline Findings & Measurement Caveats

- **Metal 4 `matmul2d` Neural Accelerators, `simdgroup_matrix`, and zero-copy 16 KiB UMA:** Two-tier MSL kernels (`mpp::tensor_ops::matmul2d` with IEEE FP32 `cooperative_tensor` accumulation on `Apple10`/`Apple11` plus 2D-swizzled `64x64` zero-spill `simdgroup_matrix`) paired with cached 16 KiB page-aligned `newBufferWithBytesNoCopy:` UMA binding lifted `Glacier.Tensor` FP32 GEMM **`3.26x`** to **`3.55 TFLOPS`** (`0.605 ms` at `1024³`; **`4.77 TFLOPS`** at `2048³`), FP16 GEMM **`8.47x`** to **`16.63 TFLOPS`** (`1.033 ms` at `2048³`, **`16.87 TFLOPS`** resident, and **`19.34 TFLOPS`** at `4096³`), BF16 GEMM to **`8.81 / 16.77 TFLOPS`** resident (`1024³` / `2048³`), and FlashAttention **`6.13x`** to **`595.53 GFLOPS`** (`0.902 ms`). In `Glacier.Inference`, `gqa_decode_attention_f32` accelerated **`6.31x`** to **`29.82 GB/s`** (`0.142 ms`), while packed 128-byte/simdgroup `uint` loads pushed `matvec_q4_k` to **`51.12 GB/s`** (`0.185 ms`, **`1.30x`**). `Glacier.Onnx` `onnx_conv2d` jumped **`3.36x`** to **`694.12 GFLOPS`**.
- **ARMv8 2-`PMULL` Montgomery GHASH and dynamic work-stealing (`Glacier.Codec`):** Unrolled 15-register `Aes.Arm64` CTR + 2-`PMULL` Montgomery reduction (`0xC200_0000_0000_0000UL`), user-space `Claimed`-spin barrier reuse, 6-big-core static chunks (`256 KiB .. < 4 MiB`), and 10-worker `64 KiB` dynamic work-stealing tiles (`>= 4 MiB`) lifted `16 MiB` `aes_256_gcm_encrypt` **`388.13x`** (`152.07` -> **`59,022.5 MB/s`**, `61.89 GB/s` SI, `0.271 ms`) and `aes_256_gcm_decrypt` **`275.60x`** (`152.19` -> **`41,944.3 MB/s`**, `43.98 GB/s` SI, `0.382 ms`), while `1 MB` throughput reached **`42.26 / 32.80 GB/s`** (`0 B` steady heap alloc).
- **ARM64 NEON vectorization across tabular, cluster, tensor, and media kernels:**
  1. `Glacier.Polaris` two-phase `Vector128` predicate masks and 64-index bulk stores cut 10M-row `Int64` filtering **`4.09x`** vs Pass-2 (`4.84` -> **`1.18 ms`**), taking #1 across all 5 fleet hosts.
  2. `Glacier.Cluster` `fp8_quantize` replaced scalar quantization (`1.023 GB/s`) with vectorized `AdvSimd` E4M3 packing (**`7.025 GB/s`**, **`6.87x`**).
  3. `Glacier.Media` vectorized `png_select_apply_best_filter` (**`3.175 GB/s`**, **`6.89x`**), `rgb_to_yuv420p` (**`2,493.36 MP/s`**, **`2.86x`**), and 4-byte `png_unfilter_paeth` (**`1.067 GB/s`**, **`2.13x`**).
  4. `Glacier.Tensor` `AdvSimd.Arm64` `8x12` (24-accumulator) micro-kernels lifted `1024³` CPU GEMM **`1.76x`** vs Pass-2 (`320.9` -> **`566.1 GFLOPS`**).
- **Single-dispatch commit overhead vs UMA bandwidth:** Back-to-back unbatched `Glacier.Gpu` `vector_add` calls cost **`107.56 us/dispatch`** (`90.62–107.56 us` commit+wait round-trip), whereas resident `64 MiB/vec` zero-copy `MTLStorageModeShared` buffers sustain **`133.75 GB/s`**. Encoding multi-kernel graphs into a single `MTLCommandBuffer` amortizes commit latency across entire forward passes.
- **Scope caveats:**
  1. `Glacier.Storage` `FastLanesBitUnpacker` figures (**`261.33 GB/s`** `u32`, **`599.19 GB/s`** `u64`) repeat an L1-hot `1 KiB` tile `1,024` times rather than streaming from cold DRAM.
  2. Headless CLI benchmarks did not exercise GUI presentation swapchains (`MetalSwapchain`, `MetalMobileSwapchain`).

---

## Published NuGet Release Wave (2026-12-21)

All 22 updated repositories completed topological rollout (Waves 0–4) with 24 published packages live on `nuget.org` alongside `Glacier.Polaris 1.2.11`.

| Wave | Repository | Published NuGet Version | Companion In-Repo Packages |
| :---: | :--- | :---: | :--- |
| 0 | `Glacier.Gpu` | `2.1.0` | — |
| 0 | `Glacier.Codec` | `1.8.0` | `Glacier.Codec.Gpu` `1.4.0`, `Glacier.Codec.Gpu.Cli` `1.3.0` |
| 0 | `Glacier.Formats` | `2.1.0` | — |
| 0 | `Glacier.Graphics` | `2.1.0` | — |
| 0 | `Glacier.Quant` | `1.7.0` | — |
| 0 | `Glacier.Sci` | `1.1.0` | — |
| 1 | `Glacier.Storage` | `1.3.0` | — |
| 1 | `Glacier.Clavier` | `1.3.0` | — |
| 1 | `Glacier.Vector` | `2.1.0` | `Glacier.Vector.Host` `2.1.0` |
| 1 | `Glacier.Onnx` | `2.1.0` (`Glacier.Onnx.Gpu` `2.1.0`) | `Glacier.Onnx.Cli` `2.1.0` |
| 1 | `Glacier.Tensor` | `2.1.0` | — |
| 1 | `Glacier.ML` | `2.1.0` | — |
| 2A | `Glacier.Plot` | `2.1.0` | — |
| 2A | `Glacier.Game` | `2.1.0` | — |
| 2A | `Glacier.Inference` | `1.16.0` (`Glacier.Inference.Cli` `1.16.0`) | — |
| 2B | `Glacier.Media` | `1.3.0` | — |
| 2B | `Glacier.Tune` | `1.10.0` | — |
| 2B | `Glacier.Cluster` | `1.5.0` | — |
| 2B | `Glacier.MemEx` | `1.6.3` | `Glacier.MemEx.Gateway` `1.6.3` |
| 3 | `Glacier.Vision` | `2.1.0` | `.Gpu`, `.Neural`, `.Video`, `.App` `2.1.0` |
| 3 | `Glacier.Agent` | `1.12.0` | — |
| 4 | `Glacier.Serve` | `1.12.0` | — |
| — | `Glacier.Polaris` | `1.2.11` | Pre-existing live on `nuget.org`; pinned across Waves 1–4 |
