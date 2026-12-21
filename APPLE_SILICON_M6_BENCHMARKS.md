# Apple Silicon M6 Benchmarks

Measured on `2026-12-21T19:24:21.5888940Z` against synced source trees for the 21 Apple Silicon M6 ported repositories (20 benchmarked backend repositories plus `Glacier.Compute`). All **81 / 81** benchmarks completed with `0` warnings, `0` errors, and `0` N/A entries.

See [CATALOG.md](CATALOG.md) and [ARCHITECTURE.md](ARCHITECTURE.md) for tier placement and the multi-vendor GPU design.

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
| **ARM64 Intrinsics** | `AdvSimd=True`, `AdvSimd.Arm64=True`, `Aes.Arm64=True`, `Sha256.Arm64=True`, `Dp.Arm64=True` |

---

## Methodology

A single temporary Release console harness (`M6Bench.csproj`, `<Optimize>true</Optimize>`, `0` warnings) ran under a serialized host lock (`/tmp/glacier_m6_test.lock`), `DOTNET_GCHeapHardLimit=0x200000000`, and `-m:4`. No repository source was modified for benchmarking.

Each case ran warmup iterations followed by timed steady-state iterations using `Stopwatch` wall-clock time, reporting **median**, **mean**, and **p95** latency. Resident Metal 4 benchmarks allocate `MTLResourceStorageModeShared` UMA buffers outside the timed loop so measurements cover kernel dispatch, execution, and `Synchronize()`. Span-based wrappers (`Glacier.Game` span variants, `Glacier.Tensor` host-tensor calls, `Glacier.Plot`, and `Glacier.Codec` batch hashing) include staging overhead in the timed path, noted in the table. Internal kernels in `Glacier.Onnx` (`MetalKernelExecutor`) and `Glacier.ML` (`MetalMlBackend`) were bound via `Delegate.CreateDelegate` and reflection inside the temporary harness.

---

## 1. Metal 4 GPU Backends (12 Repositories)

| Repo | Version | Benchmark | Shape | Warmup/Iters | Median (ms) | Mean (ms) | p95 (ms) | Primary | Secondary | Notes |
| :--- | :---: | :--- | :--- | :---: | ---: | ---: | ---: | ---: | ---: | :--- |
| `Glacier.Gpu` | `2.1.0` | `dispatch_latency_vector_add` | `N=4096, 500 dispatches` | 1/5 | 45.3095 | 44.8197 | 46.3112 | **90.62 us/dispatch** | — | Back-to-back commit+wait round-trip |
| `Glacier.Gpu` | `2.1.0` | `vector_add_fp32_uma` | `64 MiB/vec (192 MiB total)` | 5/30 | 1.5747 | 1.6186 | 1.7972 | **127.85 GB/s** | — | Zero-copy `MTLStorageModeShared` |
| `Glacier.Tensor` | `2.1.0` | `gemm_fp32` | `1024x1024x1024` | 5/30 | 1.9726 | 1.9690 | 2.0434 | **1,088.7 GFLOPS** | 1.089 TFLOPS | `GpuAccelerator.AcceleratedMatMul` (Metal) |
| `Glacier.Tensor` | `2.1.0` | `gemm_fp16` | `2048x2048x2048` | 5/25 | 8.7508 | 8.7144 | 8.8826 | **1.963 TFLOPS** | 1,963.2 GFLOPS | `GpuAccelerator.AcceleratedMatMul<Half>` (Metal) |
| `Glacier.Tensor` | `2.1.0` | `flash_attention_f32` | `B=1,H=8,S=512,D=64` | 5/25 | 5.5295 | 5.5902 | 5.7956 | **97.09 GFLOPS** | 5.529 ms | Non-causal `FlashAttentionKernels.Forward` (Metal) |
| `Glacier.Inference` | `1.16.0` | `matvec_fp16` | `4096x4096` | 5/40 | 0.4023 | 0.4074 | 0.4398 | **83.49 GB/s** | 402.30 us | Warm UMA resident |
| `Glacier.Inference` | `1.16.0` | `matvec_q8_0` | `4096x4096` | 5/40 | 0.3061 | 0.3159 | 0.3520 | **58.33 GB/s** | 306.15 us | Warm UMA resident (34B/32-elem block) |
| `Glacier.Inference` | `1.16.0` | `matvec_q4_k` | `4096x4096` | 5/40 | 0.2412 | 0.2418 | 0.2651 | **39.26 GB/s** | 241.20 us | Warm UMA resident (144B/256-elem superblock) |
| `Glacier.Inference` | `1.16.0` | `gemm_f16_simdgroup_f32` | `512x512x512` | 5/40 | 0.2509 | 0.2543 | 0.3022 | **1.070 TFLOPS** | 250.90 us | Warm UMA resident |
| `Glacier.Inference` | `1.16.0` | `rmsnorm_f32` | `16x4096` | 5/50 | 0.1166 | 0.1294 | 0.2160 | **4.637 GB/s** | 116.60 us | Warm UMA resident |
| `Glacier.Inference` | `1.16.0` | `gqa_decode_attention_f32` | `H_q=32,H_kv=8,D=128,seq=512` | 5/40 | 0.8945 | 0.9102 | 1.0155 | **4.725 GB/s** | 894.55 us | Warm UMA resident |
| `Glacier.Vector` | `2.1.0` | `dot_scan_fp32_public` | `N=32768,D=128` | 5/30 | 0.2276 | 0.3202 | 0.5773 | **143.97 M vec/s** | 73.71 GB/s | Cached UMA `ScanChunkGpu` (auto split-K) |
| `Glacier.Vector` | `2.1.0` | `dot_scan_splitk_fp32` | `N=32768,D=128` | 5/30 | 0.2288 | 0.2268 | 0.2408 | **143.19 M vec/s** | 73.31 GB/s | Cached UMA split-K=true |
| `Glacier.Vector` | `2.1.0` | `dot_scan_nosplitk_fp32` | `N=32768,D=128` | 5/30 | 0.2394 | 0.2376 | 0.2518 | **136.88 M vec/s** | 70.08 GB/s | Cached UMA split-K=false |
| `Glacier.Vector` | `2.1.0` | `l2_scan_fp32` | `N=32768,D=128` | 5/30 | 0.2209 | 0.2193 | 0.2254 | **148.34 M vec/s** | 75.95 GB/s | Cached UMA L2 split-K=true |
| `Glacier.Vector` | `2.1.0` | `int8_dot_scan` | `N=32768,D=128` | 5/30 | 0.1606 | 0.1572 | 0.1632 | **204.03 M vec/s** | 26.12 GB/s | Cached UMA INT8 |
| `Glacier.Plot` | `2.1.0` | `minmax_decimate_fp32` | `1M pts -> 2000 px` | 5/30 | 0.2917 | 0.2981 | 0.3425 | **3,428.8 M pts/s** | 27.43 GB/s | — |
| `Glacier.Plot` | `2.1.0` | `transform_coords_fp32` | `1M pts` | 5/30 | 0.4853 | 0.4864 | 0.4971 | **2,060.6 M pts/s** | 32.97 GB/s | — |
| `Glacier.Plot` | `2.1.0` | `lttb_bucket_averages_fp32` | `1M pts -> 2000 buckets` | 5/30 | 0.2993 | 0.2992 | 0.3034 | **3,341.1 M pts/s** | 26.73 GB/s | — |
| `Glacier.Plot` | `2.1.0` | `kde_evaluate_fp32` | `10K samples x 512 grid` | 5/30 | 0.6083 | 0.6404 | 0.6397 | **8,416.2 M evals/s** | 0.608 ms | — |
| `Glacier.Onnx` | `2.1.0` | `onnx_gemm` | `512x512x512` | 5/30 | 0.4508 | 0.4530 | 0.4803 | **595.40 GFLOPS** | 0.451 ms | Warm `MetalKernelExecutor` |
| `Glacier.Onnx` | `2.1.0` | `onnx_conv2d` | `N=1,C=64->64,56x56,3x3` | 5/30 | 1.1201 | 1.1336 | 1.1962 | **206.41 GFLOPS** | 1.120 ms | Warm `MetalKernelExecutor` |
| `Glacier.Onnx` | `2.1.0` | `onnx_rmsnorm` | `16x4096` | 5/40 | 0.1224 | 0.1253 | 0.1439 | **4.419 GB/s** | 122.35 us | Warm `MetalKernelExecutor` |
| `Glacier.Onnx` | `2.1.0` | `onnx_attention_sdpa` | `B=1,H=8,S=256,D=64 (causal)` | 5/30 | 0.5255 | 0.5440 | 0.5626 | **255.41 GFLOPS** | 0.525 ms | Warm `MetalKernelExecutor` |
| `Glacier.Tune` | `1.10.0` | `gemm_f32_batch` | `B=8,K=1024,M=1024` | 5/30 | 0.1834 | 0.1820 | 0.1888 | **91.50 GFLOPS** | 183.35 us | — |
| `Glacier.Tune` | `1.10.0` | `gemm_q4_k_bwd` | `B=8,K=1024,M=1024` | 5/30 | 0.3826 | 0.3863 | 0.4167 | **43.86 GFLOPS** | 382.55 us | — |
| `Glacier.Tune` | `1.10.0` | `gemm_q8_0_bwd` | `B=8,K=1024,M=1024` | 5/30 | 0.2880 | 0.2909 | 0.3530 | **58.25 GFLOPS** | 288.00 us | — |
| `Glacier.Tune` | `1.10.0` | `rmsnorm_bwd` | `B=8,D=2048` | 5/40 | 0.1253 | 0.1296 | 0.1442 | **1.634 GB/s** | 125.35 us | — |
| `Glacier.Tune` | `1.10.0` | `lora_proj_lr` | `B=8,D=2048,R=16` | 5/40 | 0.1199 | 0.1246 | 0.1466 | **4.373 GFLOPS** | 119.90 us | — |
| `Glacier.Tune` | `1.10.0` | `ce_tile_stats` | `B=8,V=2048` | 5/40 | 0.1113 | 0.1134 | 0.1287 | **0.589 GB/s** | 111.25 us | — |
| `Glacier.Vision` | `2.1.0` | `vision_rgb24_to_gray8` | `1920x1080` | 5/30 | 0.1450 | 0.1463 | 0.1637 | **14,300.7 MP/s** | 0.145 ms | — |
| `Glacier.Vision` | `2.1.0` | `vision_resize_bilinear_u8` | `1920x1080 -> 1920x1080` | 5/30 | 0.1577 | 0.1575 | 0.1705 | **13,149.0 MP/s** | 0.158 ms | — |
| `Glacier.Vision` | `2.1.0` | `vision_gaussian_blur_u8` | `1920x1080 (r=2)` | 5/30 | 0.4716 | 0.4960 | 0.5836 | **4,396.9 MP/s** | 0.472 ms | — |
| `Glacier.Vision` | `2.1.0` | `vision_sobel_u8` | `1920x1080` | 5/30 | 0.1549 | 0.1568 | 0.1713 | **13,386.7 MP/s** | 0.155 ms | — |
| `Glacier.Vision` | `2.1.0` | `vision_fused_preprocess_nchw` | `1920x1080 -> NCHW float` | 5/30 | 0.3896 | 0.3943 | 0.4212 | **5,322.4 MP/s** | 0.390 ms | — |
| `Glacier.Codec` | `1.8.0` | `blake3_batch_metal` | `262144 x 64B (16 MiB)` | 5/25 | 0.7528 | 0.8048 | 1.1246 | **348.23 MH/s** | 22.29 GB/s | — |
| `Glacier.Codec` | `1.8.0` | `sha256_batch_metal` | `262144 x 64B (16 MiB)` | 5/25 | 1.0136 | 0.9975 | 1.0385 | **258.63 MH/s** | 16.55 GB/s | — |
| `Glacier.ML` | `2.1.0` | `kmeans_assign_fp32` | `N=65536,K=32,D=64` | 5/25 | 0.5919 | 0.9235 | 1.7694 | **110.72 M pts/s** | 28.34 GB/s | — |
| `Glacier.ML` | `2.1.0` | `kmeans_reduce_fp32` | `N=65536,K=32,D=64` | 5/25 | 1.0052 | 1.0413 | 1.0212 | **65.20 M pts/s** | 16.69 GB/s | — |
| `Glacier.ML` | `2.1.0` | `gbdt_hist_fp32` | `N=65536,bins=256` | 5/30 | 0.1290 | 0.1299 | 0.1437 | **508.03 M rows/s** | 6.604 GB/s | — |
| `Glacier.ML` | `2.1.0` | `knn_dist_sq_fp32` | `Nq=256,Nc=65536,D=64` | 3/20 | 11.1074 | 11.1315 | 11.5969 | **1,510.5 M pairs/s** | 193.34 GFLOPS | `Nq=256` to avoid 16 GiB full matrix |
| `Glacier.Game` | `2.1.0` | `simulate_particles_2d_span` | `N=262144` | 5/30 | 0.4373 | 0.5114 | 0.7655 | **599.46 M particles/s** | 0.437 ms | Includes span copy into/out of UMA |
| `Glacier.Game` | `2.1.0` | `simulate_particles_2d_resident` | `N=262144` | 5/30 | 0.1510 | 0.1462 | 0.1581 | **1,736.6 M particles/s** | 0.151 ms | Zero-copy resident `MTLBuffer` |
| `Glacier.Game` | `2.1.0` | `simulate_particles_bounded_2d` | `N=262144` | 5/30 | 0.4309 | 0.4332 | 0.4477 | **608.29 M particles/s** | 0.431 ms | Includes span copy into/out of UMA |
| `Glacier.Agent` | `1.12.0` | `sbpl_spawn_teardown` | `/usr/bin/true (10 runs)` | 1/10 | 13.4954 | 13.5490 | 14.1025 | **13.50 ms** | — | `macOS:seatbelt(fs,net)+setpgid+rlimit(core)` |

---

## 2. ARM64 Hardware Crypto (`Glacier.Codec`)

| Repo | Version | Benchmark | Shape | Warmup/Iters | Median (ms) | Mean (ms) | p95 (ms) | Primary | Secondary | Notes |
| :--- | :---: | :--- | :--- | :---: | ---: | ---: | ---: | ---: | ---: | :--- |
| `Glacier.Codec` | `1.8.0` | `aes_256_gcm_encrypt` | `16 MiB` | 5/25 | 105.2120 | 105.2132 | 105.3804 | **152.07 MB/s** | 0.160 GB/s | `Aes.Arm64=True`; GHASH is scalar on ARM64 |
| `Glacier.Codec` | `1.8.0` | `aes_256_gcm_decrypt` | `16 MiB` | 5/25 | 105.1347 | 105.6309 | 105.7274 | **152.19 MB/s** | 0.160 GB/s | `Aes.Arm64=True`; GHASH is scalar on ARM64 |

---

## 3. ARM64 NEON CPU (`AdvSimd.Arm64`) Backends (8 Repositories)

| Repo | Version | Benchmark | Shape | Warmup/Iters | Median (ms) | Mean (ms) | p95 (ms) | Primary | Secondary | vs Scalar | Notes |
| :--- | :---: | :--- | :--- | :---: | ---: | ---: | ---: | ---: | ---: | ---: | :--- |
| `Glacier.Quant` | `1.7.0` | `hadamard_sylvester_256` | `65536 floats (256x256)` | 5/40 | 0.0122 | 0.0122 | 0.0122 | **21.49 GB/s** | 0.092 scalar ms | 7.57x | — |
| `Glacier.Quant` | `1.7.0` | `htq2_gemv_soa` | `1024x1024 (1T)` | 5/40 | 0.0667 | 0.0671 | 0.0694 | **31.44 GFLOPS** | 4.421 GB/s | 3.23x | `GemvHtq2SoaAvx2` dispatches to `AdvSimd` on ARM64 |
| `Glacier.Quant` | `1.7.0` | `htq3_gemv_soa` | `1024x1024 (1T)` | 5/40 | 0.0934 | 0.0942 | 0.0970 | **22.45 GFLOPS** | 4.561 GB/s | 3.76x | `GemvHtq3SoaAvx2` dispatches to `AdvSimd` on ARM64 |
| `Glacier.Quant` | `1.7.0` | `q8_0_quantize` | `N=65536` | 5/40 | 0.0167 | 0.0167 | 0.0169 | **15.70 GB/s** | — | 5.42x | — |
| `Glacier.Quant` | `1.7.0` | `q8_0_dequantize` | `N=65536` | 5/40 | 0.0047 | 0.0047 | 0.0048 | **55.78 GB/s** | — | 4.80x | — |
| `Glacier.Quant` | `1.7.0` | `q4_k_quantize` | `N=65536` | 5/40 | 0.0281 | 0.0281 | 0.0283 | **9.329 GB/s** | — | 3.83x | — |
| `Glacier.Quant` | `1.7.0` | `q4_k_dequantize` | `N=65536` | 5/40 | 0.0046 | 0.0046 | 0.0046 | **56.99 GB/s** | — | 4.70x | — |
| `Glacier.Quant` | `1.7.0` | `fp8_e4m3_quantize` | `N=65536` | 5/40 | 0.0396 | 0.0399 | 0.0424 | **6.620 GB/s** | — | 4.57x | — |
| `Glacier.Quant` | `1.7.0` | `fp8_e4m3_dequantize` | `N=65536` | 5/40 | 0.0179 | 0.0179 | 0.0180 | **14.64 GB/s** | — | 1.35x | — |
| `Glacier.Quant` | `1.7.0` | `nariq_dot_tile_row` | `4096 x 16` | 5/40 | 0.0129 | 0.0128 | 0.0148 | **318.75 M rows/s** | 10.20 GFLOPS | 3.02x | — |
| `Glacier.Formats` | `2.1.0` | `parquet_bloom_filter_check` | `100K lookups` | 5/40 | 0.1031 | 0.1025 | 0.1056 | **969.93 M checks/s** | 0.103 ms | — | — |
| `Glacier.Formats` | `2.1.0` | `bit_unpack_4bit` | `N=1048576` | 5/40 | 0.1491 | 0.1504 | 0.1560 | **28.13 GB/s (out)** | 3.516 GB/s (in) | — | — |
| `Glacier.Formats` | `2.1.0` | `bit_unpack_8bit` | `N=1048576` | 5/40 | 0.0510 | 0.0515 | 0.0536 | **82.32 GB/s (out)** | 20.58 GB/s (in) | — | — |
| `Glacier.Formats` | `2.1.0` | `bit_unpack_16bit` | `N=1048576` | 5/40 | 0.0512 | 0.0521 | 0.0542 | **81.84 GB/s (out)** | 40.92 GB/s (in) | — | — |
| `Glacier.Formats` | `2.1.0` | `byte_stream_split_encode_f32` | `4 MiB` | 5/40 | 0.1031 | 0.1034 | 0.1057 | **40.68 GB/s** | — | — | — |
| `Glacier.Formats` | `2.1.0` | `byte_stream_split_decode_f32` | `4 MiB` | 5/40 | 0.0677 | 0.0683 | 0.0700 | **61.95 GB/s** | — | — | — |
| `Glacier.Storage` | `1.3.0` | `fastlanes_unpack16_u32` | `1M elems (8-bit)` | 5/40 | 0.0151 | 0.0234 | 0.0173 | **277.77 GB/s (out)** | — | 3.10x | L1-hot single 1 KiB tile reused 1024x |
| `Glacier.Storage` | `1.3.0` | `fastlanes_unpack8_u64` | `1M elems (12-bit)` | 5/40 | 0.0134 | 0.0206 | 0.0153 | **628.36 GB/s (out)** | — | 1.98x | L1-hot single 1 KiB tile reused 1024x |
| `Glacier.Graphics` | `2.1.0` | `jpeg_aan_fdct_8x8` | `16384 blocks` | 5/40 | 0.2253 | 0.2253 | 0.2282 | **72.72 M blocks/s** | 0.225 ms | — | — |
| `Glacier.Graphics` | `2.1.0` | `jpeg_aan_idct_8x8` | `16384 blocks` | 5/40 | 0.2401 | 0.2416 | 0.2495 | **68.24 M blocks/s** | 0.240 ms | — | — |
| `Glacier.Graphics` | `2.1.0` | `png_apply_paeth` | `1920x1080 RGBA` | 5/30 | 1.0406 | 1.0468 | 1.0592 | **7.971 GB/s** | — | — | — |
| `Glacier.Graphics` | `2.1.0` | `png_reconstruct_up` | `1920x1080 RGBA` | 5/30 | 0.2335 | 0.2378 | 0.2522 | **35.52 GB/s** | — | — | — |
| `Glacier.Graphics` | `2.1.0` | `subgroup_exclusive_add_32` | `4 MiB uint32` | 5/40 | 0.1053 | 0.1061 | 0.1106 | **39.83 GB/s** | — | 3.56x | — |
| `Glacier.Media` | `1.3.0` | `convert_rgb_to_bgr_row` | `1920x1080` | 5/40 | 0.0759 | 0.0840 | 0.0789 | **27,320.2 MP/s** | 81.96 GB/s | — | — |
| `Glacier.Media` | `1.3.0` | `rgb_to_yuv420p` | `1920x1080` | 5/30 | 2.3794 | 2.3827 | 2.3992 | **871.48 MP/s** | 2.614 GB/s | — | — |
| `Glacier.Media` | `1.3.0` | `png_select_apply_best_filter` | `1920x1080 RGBA` | 5/25 | 17.9958 | 17.9960 | 18.2227 | **0.461 GB/s** | — | — | Sequential byte dependency in Paeth predictor |
| `Glacier.Media` | `1.3.0` | `png_unfilter_paeth` | `1920x1080 RGBA` | 5/30 | 16.5744 | 16.6508 | 16.9462 | **0.500 GB/s** | — | — | Sequential byte dependency in Paeth predictor |
| `Glacier.Cluster` | `1.5.0` | `int8_quantize` | `1M floats (4 MiB FP32)` | 5/40 | 0.1237 | 0.1241 | 0.1279 | **33.89 GB/s (FP32)** | — | — | — |
| `Glacier.Cluster` | `1.5.0` | `int8_dequantize` | `1M floats (4 MiB FP32)` | 5/40 | 0.0557 | 0.0561 | 0.0574 | **75.30 GB/s (FP32)** | — | — | — |
| `Glacier.Cluster` | `1.5.0` | `fp8_quantize` | `1M floats (4 MiB FP32)` | 5/40 | 4.1017 | 4.1091 | 4.1771 | **1.023 GB/s (FP32)** | — | — | Scalar FP8 E4M3 quantization path |
| `Glacier.Cluster` | `1.5.0` | `fp8_dequantize` | `1M floats (4 MiB FP32)` | 5/40 | 0.1781 | 0.1776 | 0.1852 | **23.55 GB/s (FP32)** | — | — | — |
| `Glacier.Clavier` | `1.3.0` | `simd_dot_4096` | `dim=4096 x 1024` | 5/40 | 0.8831 | 0.8800 | 0.9023 | **9.499 GFLOPS** | 38.00 GB/s | — | — |
| `Glacier.Clavier` | `1.3.0` | `simd_sum_of_squares_4096` | `dim=4096 x 1024` | 5/40 | 0.8692 | 0.8843 | 0.9366 | **9.650 GFLOPS** | 19.30 GB/s | — | — |
| `Glacier.Sci` | `1.1.0` | `csr_matrix_multiply` | `4096x4096 (nnz=167936, 1.00%)` | 5/40 | 0.0864 | 0.0870 | 0.0909 | **3.887 GFLOPS** | 24.27 GB/s | — | — |

---

## Measured Trade-Offs and Open Bottlenecks

- **Dispatch vs memory bandwidth:** Back-to-back `Glacier.Gpu` `vector_add` round-trips hit **90.62 us/dispatch** (commit + wait), while large 64 MiB/vector UMA buffers sustain **127.85 GB/s**. In `Glacier.Game`, skipping span-to-UMA copies lifts 262,144-particle simulation from **599.46 M particles/s** (span copy) to **1,736.6 M particles/s** (resident `MTLBuffer`).
- **Warm LLM and tensor kernels:** `Glacier.Inference` sustained **83.49 GB/s** (`matvec_fp16`), **58.33 GB/s** (`matvec_q8_0`), **39.26 GB/s** (`matvec_q4_k`), and **1.070 TFLOPS** (`gemm_f16_simdgroup_f32` at `512x512x512`). `Glacier.Tensor` hit **1.089 TFLOPS** FP32 (`1024x1024x1024`) and **1.963 TFLOPS** FP16 (`2048x2048x2048`) through `GpuAccelerator.AcceleratedMatMul`.
- **Scalar gaps still present on ARM64:**
  1. `Glacier.Codec` `Aes256Gcm` runs AES block operations via `Aes.Arm64` (**152.07 MB/s** encrypt, **152.19 MB/s** decrypt), but GHASH still falls back to scalar outside x86-64 `PCLMULQDQ` until ARM64 `PMULL` GHASH lands.
  2. `Glacier.Cluster` `fp8_quantize` (**1.023 GB/s**) runs a scalar loop, lagging `int8_quantize` (**33.89 GB/s**) and `fp8_dequantize` (**23.55 GB/s**).
- **Benchmark scope caveats:**
  1. `Glacier.Storage` `FastLanesBitUnpacker` numbers (**277.77 GB/s** u32, **628.36 GB/s** u64) measure an L1-hot single 1 KiB tile repeated 1,024 times, not streaming DRAM bandwidth.
  2. `Glacier.Media` `png_select_apply_best_filter` (**0.461 GB/s**) and `png_unfilter_paeth` (**0.500 GB/s**) are constrained by the sequential byte dependency in the Paeth predictor.
  3. Headless compute runs did not exercise GUI swapchains (`MetalSwapchain`, `MetalMobileSwapchain`).

---

## Published NuGet Release Wave (2026-12-21)

All 22 updated repositories completed topological rollout (Waves 0–4) with 24 published packages verified live on `nuget.org` alongside pre-existing `Glacier.Polaris 1.2.11`.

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
