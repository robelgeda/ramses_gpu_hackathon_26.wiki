# Troels Hydro Kernel Profiling: Sedov3D Unigrid Level 8

Here I'm comparing the new Troels hydro kernel against the old/default mini-ramses hydro kernel on a controlled Sedov3D unigrid level-8 problem.

The new Troels hydro kernel is faster than the old/default hydro kernel for this benchmark. The strongest result is with `nsubgrid = 4`:

| Comparison | Hydro-kernel speedup | Takeaway |
|---|---:|---|
| Troels `nsubgrid=2` vs default `nsubgrid=2` | **1.25×** | Troels is faster at the same `nsubgrid`. |
| Troels `nsubgrid=4` vs default `nsubgrid=2` | **1.98×** | Best measured case. |
| Troels `nsubgrid=4` vs Troels `nsubgrid=2` | **1.59×** | Larger `nsubgrid` helps for this kernel/setup. |

The speedup is visible in the hydro integrator kernel and in the NVTX `GPU Godunov` range. End-to-end captured runtime changes only slightly because these profiled runs are dominated by initialization, output, CUDA memcpy, and file I/O.

## Cases compared

| Case | Hydro implementation | `nsubgrid` | Problem | GPU |
|---|---|---:|---|---|
| `default_n2` | old/default hydro kernel | 2 | Sedov3D unigrid level 8 | NVIDIA A100-SXM4-80GB |
| `troels_n2` | Troels hydro kernel | 2 | Sedov3D unigrid level 8 | NVIDIA A100-SXM4-80GB |
| `troels_n4` | Troels hydro kernel | 4 | Sedov3D unigrid level 8 | NVIDIA A100-SXM4-80GB |

All three reports have 10 hydro integrator launches and update the same level-8 unigrid problem, so the hydro-kernel comparison is fair at this level.

## Main hydro timings

| Case | Hydro kernel | Calls | Total hydro time | Mean launch time | Hydro % of kernel time |
|---|---|---:|---:|---:|---:|
| `default_n2` | `hydro_device_hydro_integrator_kernel_` | 10 | 222.024 ms | 22.202 ms | 86.4% |
| `troels_n2` | `hydro_device_hydro_integrator_paper_kernel_` | 10 | 178.184 ms | 17.818 ms | 84.4% |
| `troels_n4` | `hydro_device_hydro_integrator_paper_kernel_` | 10 | 111.873 ms | 11.187 ms | 78.3% |

Normalized by the estimated cell updates, the throughput improves from **0.756 Gcell-updates/s** for `default_n2` to **1.500 Gcell-updates/s** for `troels_n4`.

### Nsight Systems timeline snapshots

The three screenshots below show representative hydro-integrator launches in Nsight Systems. They visually confirm the same basic comparison as the timing table: the default kernel takes about **22 ms** per hydro launch, Troels `nsubgrid=2` takes about **18 ms**, and Troels `nsubgrid=4` takes about **11 ms**.

Figure 1: Default hydro kernel with nsubgrid=2. The selected hydro launch lasts about 22.342 ms, with grid <<<262144,1,1>>> and block <<<256,1,1>>>.

<img width="1251" height="662" alt="Screenshot 2026-05-29 at 7 32 25 PM" src="https://github.com/user-attachments/assets/de7916e1-fd72-4170-976c-f894af46d394" />

Figure 2: Troels hydro kernel with nsubgrid=2. The selected hydro launch lasts about 17.813 ms, with grid <<<262144,1,1>>> and block <<<64,1,1>>>.

<img width="1238" height="653" alt="Screenshot 2026-05-29 at 7 32 47 PM" src="https://github.com/user-attachments/assets/4bc888f1-0e1f-4412-b5fa-af966b59ac80" />

Figure 3: Troels hydro kernel with nsubgrid=4. The selected hydro launch lasts about 10.299 ms, with grid <<<32768,1,1>>> and block <<<160,1,1>>>.

<img width="1235" height="670" alt="Screenshot 2026-05-29 at 7 32 59 PM" src="https://github.com/user-attachments/assets/6252e509-9f56-40d2-ad80-504072f83443" />


## Why `nsubgrid=4` helps

The Troels kernel groups more work into each CUDA block and uses shared-memory subgrid data. Increasing `nsubgrid` from 2 to 4 changes the launch geometry substantially, as shown directly in Figures 2 and 3.

| Case | Blocks/launch | Threads/block | Estimated cells/block | Static shared memory |
|---|---:|---:|---:|---:|
| `default_n2` | 262,144 | 256 | 64 | 41,728 B |
| `troels_n2` | 262,144 | 64 | 64 | 16,320 B |
| `troels_n4` | 32,768 | 160 | 512 | 41,280 B |

The source-level stencil model explains the trend. Active cells scale like `(2*nsubgrid)^3`, while the loaded primitive/stencil region scales like `(2*nsubgrid + 4)^3`:

```text
nsubgrid = 2: active cells = 4^3 = 64,  loaded region = 8^3  = 512,  load/active ratio = 8.0
nsubgrid = 4: active cells = 8^3 = 512, loaded region = 12^3 = 1728, load/active ratio = 3.375
```

So `nsubgrid=4` updates 8× more cells per CUDA block and reduces ghost/stencil overhead per updated cell.

## NVTX cross-check

The NVTX `GPU Godunov` range closely matches the hydro-kernel totals, so the speedup is not an artifact of kernel-name filtering.

| Case | `GPU Godunov` total | Avg per call |
|---|---:|---:|
| `default_n2` | 223.008 ms | 22.301 ms |
| `troels_n2` | 180.339 ms | 18.034 ms |
| `troels_n4` | 112.753 ms | 11.275 ms |

The timeline snapshots above are consistent with these NVTX totals: the main `GPU Godunov` phase is dominated by the hydro integrator launch in each case.
