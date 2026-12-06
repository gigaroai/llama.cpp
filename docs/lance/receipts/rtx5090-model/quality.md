## FLASH_ATTN_EXT (test-backend-ops test -o FLASH_ATTN_EXT -b CUDA0)

| arm | tree | env | rc | passed | backends | FAIL lines | 'not supported' lines | wall s |
|---|---|---|---:|---|---|---:|---:|---:|
| control | control | {} | 0 | 4634/4634 | 2/2 backends passed | 0 | 1414 | 354.8 |
| default | ours | {} | 0 | 4660/4660 | 2/2 backends passed | 0 | 1414 | 368.4 |
| warp | ours | {"GGML_CUDA_FA_MMA_REROUTE_VEC": "1"} | 0 | 4660/4660 | 2/2 backends passed | 0 | 1414 | 370.4 |
| off | ours | {"GGML_CUDA_FA_Q8_MMA": "0", "GGML_CUDA_FA_Q4_MMA": "0"} | 0 | 4660/4660 | 2/2 backends passed | 0 | 1414 | 371.5 |


## Perplexity and KL divergence (llama-perplexity, WikiText-2 test, -c 8192, -b 2048, an earlier run's argv)

PPL column: for a reference-writing run the tool's 'Final estimate'; for a comparison run its 'Mean PPL(Q)'. In comparison runs the tool scores the second half of each window (4,095 positions per 8,192-token window).

| run | arm | KV | -ub | chunks | reference | PPL | mean KLD | max KLD | 99.9% KLD | same top token | RMS dp | FA kernels launched in this run | stats text sha |
|---|---|---|---:|---:|---|---|---|---:|---:|---|---|---|---|
| f16-control-vs-f16 | control | f16 | 32 | 6 | f16-control | 6.159948 ±   0.101507 | -0.000000 ±   0.000000 | 0.000059 | 0.000051 | 99.996 ± 0.004 % | 0.001 ± 0.000 % | logger v1: only cudaLaunchKernel launches seen, FA not captured | 1fbaa90ed8fcfc20 |
| f16-control | control | f16 | 32 | 6 | (writes f16-control, sha256 6746405400cf52bf) | 6.1599 +/- 0.10151 | | | | | | logger v1: only cudaLaunchKernel launches seen, FA not captured | |
| q4-control-ub2-vs-f16 | control | q4_0 | 2 | 6 | f16-control | 6.164195 ±   0.101468 | 0.012656 ±   0.002097 | 21.461720 | 1.384786 | 97.326 ± 0.103 % | 2.590 ± 0.198 % | vec K/V=q4_0 | efbc9cbe5283f3af |
| q4-control-vs-f16 | control | q4_0 | 4 | 6 | f16-control | 6.205890 ±   0.102703 | 0.011891 ±   0.001938 | 19.440804 | 1.038942 | 97.318 ± 0.103 % | 2.672 ± 0.203 % | MMA K/V=f16 (converted or f16) ncols1={4}; vec K/V=q4_0 | 8ac3d0726ccb22ae |
| q4-control-vs-q4control | control | q4_0 | 4 | 6 | q4-control | 6.205890 ±   0.102703 | -0.000000 ±   0.000000 | 0.000063 | 0.000052 | 100.000 ± 0.000 % | 0.001 ± 0.000 % | MMA K/V=f16 (converted or f16) ncols1={4}; vec K/V=q4_0 | 64fcbc5905121f21 |
| q4-control | control | q4_0 | 4 | 6 | (writes q4-control, sha256 3b4ad9eca2918177) | 6.2059 +/- 0.10270 | | | | | | MMA K/V=f16 (converted or f16) ncols1={4}; vec K/V=q4_0 | |
| q4-default-vs-f16 | default | q4_0 | 4 | 6 | f16-control | 6.205890 ±   0.102703 | 0.011891 ±   0.001938 | 19.440804 | 1.038942 | 97.318 ± 0.103 % | 2.672 ± 0.203 % | MMA K/V=q4_0 DIRECT ncols1={4}; vec K/V=q4_0 | 8ac3d0726ccb22ae |
| q4-default-vs-q4control | default | q4_0 | 4 | 6 | q4-control | 6.205890 ±   0.102703 | -0.000000 ±   0.000000 | 0.000063 | 0.000052 | 100.000 ± 0.000 % | 0.001 ± 0.000 % | MMA K/V=q4_0 DIRECT ncols1={4}; vec K/V=q4_0 | 64fcbc5905121f21 |
| q4-warp-ub2-vs-f16 | warp | q4_0 | 2 | 6 | f16-control | 6.170921 ±   0.101695 | 0.013299 ±   0.002265 | 22.045046 | 1.296216 | 97.302 ± 0.103 % | 2.461 ± 0.170 % | MMA K/V=q4_0 DIRECT ncols1={2} | da648c9cd2fc6314 |
| q4-warp-vs-f16 | warp | q4_0 | 4 | 6 | f16-control | 6.205890 ±   0.102703 | 0.011891 ±   0.001938 | 19.440804 | 1.038942 | 97.318 ± 0.103 % | 2.672 ± 0.203 % | MMA K/V=q4_0 DIRECT ncols1={2,4} | 8ac3d0726ccb22ae |
| q8-control-ub2-vs-f16 | control | q8_0 | 2 | 6 | f16-control | 6.154829 ±   0.101352 | 0.002684 ±   0.000843 | 12.400574 | 0.124463 | 98.901 ± 0.067 % | 1.299 ± 0.196 % | vec K/V=q8_0 | e8215c0ca5e4c97a |
| q8-control-vs-f16-b | control | q8_0 | 32 | 6 | f16-control | 6.149808 ±   0.101180 | 0.003008 ±   0.001113 | 22.014086 | 0.116893 | 98.893 ± 0.067 % | 1.268 ± 0.197 % | MMA K/V=f16 (converted or f16) ncols1={8}; vec K/V=q8_0 | 70d70f81a6250c7d |
| q8-control-vs-f16 | control | q8_0 | 32 | 6 | f16-control | 6.149808 ±   0.101180 | 0.003008 ±   0.001113 | 22.014086 | 0.116893 | 98.893 ± 0.067 % | 1.268 ± 0.197 % | logger v1: only cudaLaunchKernel launches seen, FA not captured | 70d70f81a6250c7d |
| q8-control-vs-q8control | control | q8_0 | 32 | 6 | q8-control | 6.149808 ±   0.101180 | 0.000000 ±   0.000000 | 0.000065 | 0.000052 | 99.996 ± 0.004 % | 0.001 ± 0.000 % | MMA K/V=f16 (converted or f16) ncols1={8}; vec K/V=q8_0 | 2ea5ee103e729d1a |
| q8-control | control | q8_0 | 32 | 6 | (writes q8-control, sha256 f8e3e8b1f838f129) | 6.1498 +/- 0.10118 | | | | | | MMA K/V=f16 (converted or f16) ncols1={8}; vec K/V=q8_0 | |
| q8-default-vs-f16-b | default | q8_0 | 32 | 6 | f16-control | 6.149808 ±   0.101180 | 0.003008 ±   0.001113 | 22.014086 | 0.116893 | 98.893 ± 0.067 % | 1.268 ± 0.197 % | MMA K/V=q8_0 DIRECT ncols1={8s}; vec K/V=q8_0 | 70d70f81a6250c7d |
| q8-default-vs-f16 | default | q8_0 | 32 | 6 | f16-control | 6.149808 ±   0.101180 | 0.003008 ±   0.001113 | 22.014086 | 0.116893 | 98.893 ± 0.067 % | 1.268 ± 0.197 % | logger v1: only cudaLaunchKernel launches seen, FA not captured | 70d70f81a6250c7d |
| q8-default-vs-q8control | default | q8_0 | 32 | 6 | q8-control | 6.149808 ±   0.101180 | 0.000000 ±   0.000000 | 0.000065 | 0.000052 | 99.996 ± 0.004 % | 0.001 ± 0.000 % | MMA K/V=q8_0 DIRECT ncols1={8s}; vec K/V=q8_0 | 2ea5ee103e729d1a |
| q8-warp-ub2-vs-f16 | warp | q8_0 | 2 | 6 | f16-control | 6.159093 ±   0.101449 | 0.002293 ±   0.000578 | 9.987287 | 0.120810 | 98.954 ± 0.065 % | 1.468 ± 0.209 % | MMA K/V=q8_0 DIRECT ncols1={2s} | 34b96ca9c58bae89 |
| q8-warp-vs-f16 | warp | q8_0 | 32 | 6 | f16-control | 6.149808 ±   0.101180 | 0.003008 ±   0.001113 | 22.014086 | 0.116893 | 98.893 ± 0.067 % | 1.268 ± 0.197 % | MMA K/V=q8_0 DIRECT ncols1={2s,8s} | 70d70f81a6250c7d |

Pairs with identical statistics text (every printed per-chunk and summary figure equal):
- q4-control-ub2-vs-f16 vs q4-warp-ub2-vs-f16: DIFFERENT
- q4-control-vs-f16 vs q4-default-vs-f16: IDENTICAL
- q4-control-vs-f16 vs q4-warp-vs-f16: IDENTICAL
- q4-control-vs-q4control vs q4-default-vs-q4control: IDENTICAL
- q4-default-vs-f16 vs q4-warp-vs-f16: IDENTICAL
- q8-control-ub2-vs-f16 vs q8-warp-ub2-vs-f16: DIFFERENT
- q8-control-vs-f16-b vs q8-control-vs-f16: IDENTICAL
- q8-control-vs-f16-b vs q8-default-vs-f16-b: IDENTICAL
- q8-control-vs-f16-b vs q8-default-vs-f16: IDENTICAL
- q8-control-vs-f16-b vs q8-warp-vs-f16: IDENTICAL
- q8-control-vs-f16 vs q8-default-vs-f16-b: IDENTICAL
- q8-control-vs-f16 vs q8-default-vs-f16: IDENTICAL
- q8-control-vs-f16 vs q8-warp-vs-f16: IDENTICAL
- q8-control-vs-q8control vs q8-default-vs-q8control: IDENTICAL
- q8-default-vs-f16-b vs q8-default-vs-f16: IDENTICAL
- q8-default-vs-f16-b vs q8-warp-vs-f16: IDENTICAL
- q8-default-vs-f16 vs q8-warp-vs-f16: IDENTICAL
