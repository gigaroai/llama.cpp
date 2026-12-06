### decode-q4_0-mtp2-ctx262144

| prompt tokens | control t/s (r1, r2) | default t/s (r1, r2) | warp t/s (r1, r2) | yolo t/s (r1, r2) | default vs control (mean; r1, r2) | default text == control (r1, r2) | warp vs control (mean; r1, r2) | warp text == control (r1, r2) | yolo vs control (mean; r1, r2) | yolo text == control (r1, r2) | r1 text == r2 text (per arm) |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 64211 | 75.06, 76.30 | 93.61, 94.85 | 94.85, 94.16 | 88.21, 88.70 | x1.245; x1.247, x1.243 | yes, yes | x1.249; x1.264, x1.234 | yes, yes | x1.169; x1.175, x1.162 | NO, NO | control:yes default:yes warp:yes yolo:yes |
| 128415 | 59.32, 60.11 | 85.82, 86.67 | 88.73, 89.52 | 88.67, 87.29 | x1.444; x1.447, x1.442 | yes, yes | x1.492; x1.496, x1.489 | yes, yes | x1.473; x1.495, x1.452 | NO, NO | control:yes default:yes warp:yes yolo:yes |
| 192623 | 46.87, 46.47 | 79.14, 75.28 | 78.64, 78.76 | 78.61, 78.26 | x1.654; x1.688, x1.620 | yes, yes | x1.686; x1.678, x1.695 | yes, yes | x1.681; x1.677, x1.684 | NO, NO | control:yes default:yes warp:yes yolo:yes |
| 248805 | 40.60, 41.03 | 74.01, 73.75 | 73.85, 74.29 | 77.58, 75.97 | x1.810; x1.823, x1.797 | yes, yes | x1.815; x1.819, x1.810 | yes, yes | x1.881; x1.911, x1.851 | NO, NO | control:yes default:yes warp:yes yolo:yes |

yolo arm (REROUTE_VEC=1, Q8/Q4_MMA_MAX_QUERIES=4096) against the other arms, mean of the repeats; faster/slower = more than 2% apart:

| prompt tokens | yolo t/s (r1, r2) | vs control | vs default | vs warp (REROUTE_VEC=1) | yolo text == control | yolo text == warp | yolo r1 == r2 |
|---|---|---|---|---|---|---|---|
| 64211 | 88.21, 88.70 | x1.169 faster | x0.939 slower | x0.936 slower | NO, NO | NO, NO | yes |
| 128415 | 88.67, 87.29 | x1.473 faster | x1.020 faster | x0.987 same | NO, NO | NO, NO | yes |
| 192623 | 78.61, 78.26 | x1.681 faster | x1.016 same | x0.997 same | NO, NO | NO, NO | yes |
| 248805 | 77.58, 75.97 | x1.881 faster | x1.039 faster | x1.036 faster | NO, NO | NO, NO | yes |

- control-r1: threads 12; cmn  common_param: system_info: n_threads = 12 (n_threads_batch = 12) / 120 | CUDA : ARCHS = 1200 | USE_GRAPHS; cgroup throttled periods 0 of 3943; n_ctx 262144; slots 1; peak VRAM 23524.0 MiB; after load: 23468 MiB, 48
- control-r2: threads 12; cmn  common_param: system_info: n_threads = 12 (n_threads_batch = 12) / 120 | CUDA : ARCHS = 1200 | USE_GRAPHS; cgroup throttled periods 0 of 3944; n_ctx 262144; slots 1; peak VRAM 23526.0 MiB; after load: 23468 MiB, 61
- default-r1: threads 12; cmn  common_param: system_info: n_threads = 12 (n_threads_batch = 12) / 120 | CUDA : ARCHS = 1200 | USE_GRAPHS; cgroup throttled periods 0 of 3854; n_ctx 262144; slots 1; peak VRAM 24021.0 MiB; after load: 23468 MiB, 60
- default-r2: threads 12; cmn  common_param: system_info: n_threads = 12 (n_threads_batch = 12) / 120 | CUDA : ARCHS = 1200 | USE_GRAPHS; cgroup throttled periods 0 of 3846; n_ctx 262144; slots 1; peak VRAM 24019.0 MiB; after load: 23468 MiB, 60
- warp-r1: threads 12; cmn  common_param: system_info: n_threads = 12 (n_threads_batch = 12) / 120 | CUDA : ARCHS = 1200 | USE_GRAPHS; cgroup throttled periods 0 of 3840; n_ctx 262144; slots 1; peak VRAM 23528.0 MiB; after load: 23468 MiB, 61
- warp-r2: threads 12; cmn  common_param: system_info: n_threads = 12 (n_threads_batch = 12) / 120 | CUDA : ARCHS = 1200 | USE_GRAPHS; cgroup throttled periods 0 of 3834; n_ctx 262144; slots 1; peak VRAM 23526.0 MiB; after load: 23468 MiB, 61
- yolo-r1: threads 12; cmn  common_param: system_info: n_threads = 12 (n_threads_batch = 12) / 120 | CUDA : ARCHS = 1200 | USE_GRAPHS; cgroup throttled periods 0 of 4264; n_ctx 262144; slots 1; peak VRAM 22546.0 MiB; after load: 22486 MiB, 39
- yolo-r2: threads 12; cmn  common_param: system_info: n_threads = 12 (n_threads_batch = 12) / 120 | CUDA : ARCHS = 1200 | USE_GRAPHS; cgroup throttled periods 0 of 4288; n_ctx 262144; slots 1; peak VRAM 23045.0 MiB; after load: 22486 MiB, 61

### decode-q4_0-nomtp-ctx262144

| prompt tokens | control t/s (r1, r2) | default t/s (r1, r2) | warp t/s (r1, r2) | yolo t/s (r1, r2) | default vs control (mean; r1, r2) | default text == control (r1, r2) | warp vs control (mean; r1, r2) | warp text == control (r1, r2) | yolo vs control (mean; r1, r2) | yolo text == control (r1, r2) | r1 text == r2 text (per arm) |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 64211 | 37.38, 37.67 | 37.67, 37.47 | 70.52, 70.78 | 69.16, 70.82 | x1.001; x1.008, x0.995 | yes, yes | x1.883; x1.887, x1.879 | NO, NO | x1.865; x1.850, x1.880 | NO, NO | control:yes default:yes warp:yes yolo:yes |
| 128415 | 24.82, 24.89 | 24.69, 24.69 | 67.07, 65.40 | 65.36, 67.31 | x0.994; x0.995, x0.992 | yes, yes | x2.665; x2.703, x2.627 | NO, NO | x2.669; x2.634, x2.704 | NO, NO | control:yes default:yes warp:yes yolo:yes |
| 192623 | 18.64, 18.63 | 18.52, 18.37 | 62.63, 61.92 | 62.43, 63.07 | x0.990; x0.993, x0.986 | yes, yes | x3.342; x3.360, x3.324 | NO, NO | x3.367; x3.349, x3.385 | NO, NO | control:yes default:yes warp:yes yolo:yes |
| 248805 | 15.26, 15.24 | 15.18, 15.23 | 59.64, 58.99 | 59.09, 59.61 | x0.997; x0.995, x0.999 | yes, yes | x3.890; x3.909, x3.871 | NO, NO | x3.892; x3.873, x3.911 | NO, NO | control:yes default:yes warp:yes yolo:yes |

yolo arm (REROUTE_VEC=1, Q8/Q4_MMA_MAX_QUERIES=4096) against the other arms, mean of the repeats; faster/slower = more than 2% apart:

| prompt tokens | yolo t/s (r1, r2) | vs control | vs default | vs warp (REROUTE_VEC=1) | yolo text == control | yolo text == warp | yolo r1 == r2 |
|---|---|---|---|---|---|---|---|
| 64211 | 69.16, 70.82 | x1.865 faster | x1.863 faster | x0.991 same | NO, NO | NO, NO | yes |
| 128415 | 65.36, 67.31 | x2.669 faster | x2.686 faster | x1.001 same | NO, NO | NO, NO | yes |
| 192623 | 62.43, 63.07 | x3.367 faster | x3.402 faster | x1.008 same | NO, NO | NO, NO | yes |
| 248805 | 59.09, 59.61 | x3.892 faster | x3.904 faster | x1.001 same | NO, NO | NO, NO | yes |

- control-r1: threads 12; cmn  common_param: system_info: n_threads = 12 (n_threads_batch = 12) / 120 | CUDA : ARCHS = 1200 | USE_GRAPHS; cgroup throttled periods 0 of 4059; n_ctx 262144; slots 1; peak VRAM 22347.0 MiB; after load: 21818 MiB, 63
- control-r2: threads 12; cmn  common_param: system_info: n_threads = 12 (n_threads_batch = 12) / 120 | CUDA : ARCHS = 1200 | USE_GRAPHS; cgroup throttled periods 0 of 4053; n_ctx 262144; slots 1; peak VRAM 21848.0 MiB; after load: 21818 MiB, 64
- default-r1: threads 12; cmn  common_param: system_info: n_threads = 12 (n_threads_batch = 12) / 120 | CUDA : ARCHS = 1200 | USE_GRAPHS; cgroup throttled periods 0 of 4058; n_ctx 262144; slots 1; peak VRAM 21848.0 MiB; after load: 21818 MiB, 61
- default-r2: threads 12; cmn  common_param: system_info: n_threads = 12 (n_threads_batch = 12) / 120 | CUDA : ARCHS = 1200 | USE_GRAPHS; cgroup throttled periods 0 of 4067; n_ctx 262144; slots 1; peak VRAM 22347.0 MiB; after load: 21818 MiB, 59
- warp-r1: threads 12; cmn  common_param: system_info: n_threads = 12 (n_threads_batch = 12) / 120 | CUDA : ARCHS = 1200 | USE_GRAPHS; cgroup throttled periods 0 of 3561; n_ctx 262144; slots 1; peak VRAM 22347.0 MiB; after load: 21818 MiB, 62
- warp-r2: threads 12; cmn  common_param: system_info: n_threads = 12 (n_threads_batch = 12) / 120 | CUDA : ARCHS = 1200 | USE_GRAPHS; cgroup throttled periods 0 of 3579; n_ctx 262144; slots 1; peak VRAM 21850.0 MiB; after load: 21818 MiB, 61
- yolo-r1: threads 12; cmn  common_param: system_info: n_threads = 12 (n_threads_batch = 12) / 120 | CUDA : ARCHS = 1200 | USE_GRAPHS; cgroup throttled periods 0 of 3997; n_ctx 262144; slots 1; peak VRAM 20864.0 MiB; after load: 20836 MiB, 62
- yolo-r2: threads 12; cmn  common_param: system_info: n_threads = 12 (n_threads_batch = 12) / 120 | CUDA : ARCHS = 1200 | USE_GRAPHS; cgroup throttled periods 0 of 3995; n_ctx 262144; slots 1; peak VRAM 20866.0 MiB; after load: 20836 MiB, 64
