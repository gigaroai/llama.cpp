# pod-5090: whole-model campaign on one RTX 5090, 2026-12-03

Pod POD (rented, RTX 5090 32607 MiB, driver 575.57.08, CUDA 12.8.93 toolkit, power limit 520 W, EPYC 9654, 22.95-core CPU quota).
Arms: CONTROL = llama.cpp 0df40737; OURS default = + branch lance/current-20261202-staging at bab5e4fac (tree 08ee70b2, verified on the pod), no switches;
OURS warp = same binary with GGML_CUDA_FA_MMA_REROUTE_VEC=1. Model: Qwen3.8 27B Q4_K_M, sha256 f5f1dd89... verified on the pod.

| file | content |
|---|---|
| correctness.txt | sources, FLASH_ATTN_EXT counts, the identity verdict and its one exception |
| decode.md, decode-cells.tsv, decode.tsv | decode speed per cell; one row per measurement in decode.tsv (prompt tokens, prefill t/s, t/s, draft counts, sha256, peak VRAM, temperature) |
| quality.md | FLASH_ATTN_EXT table; perplexity and KLD runs with the kernels each run launched |
| evals.md, retrieval-per-item.tsv, coding-per-item.tsv | retrieval and EvalPlus results, per-item identity |
| identity.tsv, identity-summary.txt | every default-vs-control and warp-vs-control comparison, with exceptions |
| kernels.md | launch-logger evidence: which flash-attention kernels each logged process ran |
| build-receipts.txt, commands.txt, versions.txt, sysinfo*.txt, phases.tsv | receipts, exact command lines, versions, phase times |

Raw data: ../harvest/final/out/ (server logs, raw responses, telemetry CSVs, EvalPlus outputs). Scripts: ../kit/ (on-pod), ../pctl.py, ../report_*.py, ../summarize.py, ../finalize.py.

## Method notes
- Decode: an earlier run's harness and server argv, one change: max_tokens 400 (kit/VARIANT.txt). Fresh server per arm; order per configuration
  control, default, warp, control, default, warp, each server run doing all depths. So each cell's six measurements are in A B C A B C order, but the depths
  of one configuration share a server process.
- The 1000-token cells and the no-speculation cells have ONE repeat (A B C once).
- "q4_0-nomtp-ctx262144" is NOT a configuration: same argv without --spec-type/--spec-draft-n-max. Added because with MTP 2/3 the main model's
  decode steps carry 3-4 queries, so the warp switch has nothing to reroute during generation.
- Perplexity/KLD: argv (6 x 8192 WikiText-2 tokens, -b 2048, -ub 4 for q4_0, -ub 32 for q8_0), references: f16-KV CONTROL, and per-format CONTROL
  (the off-vs-off control). Warp only acts on 1-2-query ops, so its quality runs use -ub 2 with a CONTROL twin at -ub 2.
- Retrieval: the 25 saved cases (sha256 c72900bf...), run.py unchanged except the --arm name list (kit/retrieval/run.py.diff), server argv as November.
- Code eval: EvalPlus 0.3.1, the November adapter patch (patched adapter sha256 8a9205c4..., dataset hashes fe585eb4... / ee43ecab... all equal to November),
  November server argv (ctx 262144, MTP2, -t 8 -tb 8). Differences from November: python 3.12.3 / openai 3.62.2 (was 3.11.15 / 3.16.2); scoring was NOT
  network-isolated (unshare -Urn is not permitted in the pod); a fresh server per (arm, dataset) instead of one server for both datasets.
- Launch logger: pod-ampere's LD_PRELOAD shim plus a cudaLaunchKernelExC hook (this base launches most kernels that way on sm_120). Used in every
  perplexity, retrieval and code-eval process and in one separate decode pass (klog-*); never in a timed decode run. Five early perplexity runs
  (before 01:01:42Z) used the shim without that hook and show no FA kernels; two were repeated with the fixed shim (names ending -b).


---
## decode.md

| config | prompt tokens | CONTROL t/s (r1, r2) | OURS default t/s (r1, r2) | default vs control | OURS warp t/s (r1, r2) | warp vs control | Nov old impl (5090) | default out == control | warp out == control |
|---|---:|---|---|---:|---|---:|---:|---|---|
| q4_0-mtp3-ctx196608 | 64211 | 91.04 (90.71, 91.37) | 116.46 (116.14, 116.78) | +27.9% (28.0, 27.8) | 116.16 (116.04, 116.28) | +27.6% (27.9, 27.3) | +18.2% | True | True |
| q4_0-mtp3-ctx196608 | 128415 | 71.62 (71.8, 71.44) | 109.11 (109.93, 108.29) | +52.3% (53.1, 51.6) | 108.77 (108.81, 108.73) | +51.9% (51.5, 52.2) | +36.5% | True | True |
| q4_0-mtp3-ctx196608 | 192623 | 57.85 (57.8, 57.9) | 97.79 (97.81, 97.77) | +69.0% (69.2, 68.9) | 97.72 (97.99, 97.44) | +68.9% (69.5, 68.3) | +50.0% | True | True |
| q4_0-mtp2-ctx262144 | 64211 | 77.84 (77.85, 77.82) | 95.94 (95.91, 95.96) | +23.3% (23.2, 23.3) | 96.02 (95.94, 96.1) | +23.4% (23.2, 23.5) | +21.5% | True | True |
| q4_0-mtp2-ctx262144 | 128415 | 62.17 (62.29, 62.05) | 90.1 (90.59, 89.61) | +44.9% (45.4, 44.4) | 91.4 (91.86, 90.95) | +47.0% (47.5, 46.6) | +43.0% | True | True |
| q4_0-mtp2-ctx262144 | 192623 | 49.18 (49.02, 49.34) | 80.06 (80.14, 79.99) | +62.8% (63.5, 62.1) | 80.85 (81.05, 80.65) | +64.4% (65.3, 63.5) | +61.8% | True | True |
| q4_0-mtp2-ctx262144 | 248805 | 43.05 (43.08, 43.02) | 76.58 (76.67, 76.49) | +77.9% (78.0, 77.8) | 76.23 (76.31, 76.15) | +77.1% (77.1, 77.0) | +76.2% | True | True |
| q8_0-mtp3-ctx262144 | 64211 | 94.89 (95.46, 94.32) | 116.2 (116.02, 116.39) | +22.5% (21.5, 23.4) | 116.45 (116.56, 116.34) | +22.7% (22.1, 23.3) | +15.1% | True | True |
| q8_0-mtp3-ctx262144 | 128415 | 72.01 (71.99, 72.02) | 104.01 (104.01, 104.0) | +44.4% (44.5, 44.4) | 104.7 (104.56, 104.83) | +45.4% (45.2, 45.6) | +34.2% | True | True |
| q8_0-mtp3-ctx262144 | 192623 | 60.25 (60.29, 60.21) | 97.25 (96.81, 97.69) | +61.4% (60.6, 62.2) | 97.71 (97.7, 97.73) | +62.2% (62.1, 62.3) | +49.2% | True | True |
| q4_0-mtp3-ctx196608-gen1000 | 192623 | 58.5 (58.5, None) | 99.3 (99.3, None) | +69.7% (69.7, None) | 97.09 (97.09, None) | +66.0% (66.0, None) | n/a | True | True |
| q4_0-mtp2-ctx262144-gen1000 | 248805 | 45.11 (45.11, None) | 79.48 (79.48, None) | +76.2% (76.2, None) | 80.95 (80.95, None) | +79.5% (79.5, None) | n/a | True | True |
| q4_0-nomtp-ctx262144 | 64211 | 37.87 (37.87, None) | 37.97 (37.97, None) | +0.3% (0.3, None) | 70.26 (70.26, None) | +85.5% (85.5, None) | n/a | True | False |
| q4_0-nomtp-ctx262144 | 248805 | 15.41 (15.41, None) | 15.44 (15.44, None) | +0.2% (0.2, None) | 59.07 (59.07, None) | +283.3% (283.3, None) | n/a | True | False |

| config | prompt tokens | prefill t/s control / default / warp | draft accepted:drafted control | default | warp | peak VRAM MiB control / default / warp | GPU temp C during decode control / default / warp |
|---|---:|---|---|---|---|---|---|
| q4_0-mtp3-ctx196608 | 64211 | 2727.9 / 2708.5 / 2706.5 | 231:503/231:503 | 231:503/231:503 | 231:503/231:503 | 21736.0 / 21734.0 / 21734.0 | 45.0/51.8 ; 51.1/52.1 ; 51.8/52.2 |
| q4_0-mtp3-ctx196608 | 128415 | 2159.9 / 2157.1 / 2151.1 | 236:487/236:487 | 236:487/236:487 | 236:487/236:487 | 21740.0 / 21738.0 / 21734.0 | 49.5/52.6 ; 52.2/52.8 ; 52.0/52.6 |
| q4_0-mtp3-ctx196608 | 192623 | 1806.9 / 1802.5 / 1802.0 | 235:491/235:491 | 235:491/235:491 | 235:491/235:491 | 21740.0 / 21742.0 / 21736.0 | 51.9/53.5 ; 53.4/53.5 ; 53.8/53.9 |
| q4_0-mtp2-ctx262144 | 64211 | 2703.0 / 2702.3 / 2697.5 | 217:362/217:362 | 217:362/217:362 | 217:362/217:362 | 23524.0 / 23522.0 / 23522.0 | 53.6/55.5 ; 55.6/55.4 ; 56.1/54.8 |
| q4_0-mtp2-ctx262144 | 128415 | 2153.8 / 2152.4 / 2143.5 | 221:353/221:353 | 221:353/221:353 | 221:353/221:353 | 23530.0 / 23528.0 / 23524.0 | 54.6/56.0 ; 56.4/56.3 ; 56.6/55.9 |
| q4_0-mtp2-ctx262144 | 192623 | 1800.7 / 1804.7 / 1798.1 | 214:368/214:368 | 214:368/214:368 | 214:368/214:368 | 23530.0 / 23528.0 / 23532.0 | 56.0/56.2 ; 56.6/57.1 ; 57.0/56.6 |
| q4_0-mtp2-ctx262144 | 248805 | 1579.2 / 1584.0 / 1577.1 | 216:366/216:366 | 216:366/216:366 | 216:366/216:366 | 23534.0 / 23532.0 / 23534.0 | 56.3/56.3 ; 57.5/57.1 ; 57.3/57.5 |
| q8_0-mtp3-ctx262144 | 64211 | 2679.7 / 2705.9 / 2682.7 | 232:498/232:498 | 232:498/232:498 | 232:498/232:498 | 27624.0 / 27622.0 / 27622.0 | 51.9/49.1 ; 51.8/50.9 ; 50.1/50.0 |
| q8_0-mtp3-ctx262144 | 128415 | 2148.1 / 2145.4 / 2147.1 | 234:490/234:490 | 234:490/234:490 | 234:490/234:490 | 27630.0 / 27626.0 / 27626.0 | 52.4/50.4 ; 52.4/51.5 ; 52.0/52.2 |
| q8_0-mtp3-ctx262144 | 192623 | 1797.5 / 1794.4 / 1798.6 | 242:469/242:469 | 242:469/242:469 | 242:469/242:469 | 27636.0 / 27634.0 / 27636.0 | 52.6/51.4 ; 52.6/52.8 ; 52.7/52.9 |
| q4_0-mtp3-ctx196608-gen1000 | 192623 | 1760.4 / 1758.7 / 1730.2 | 594:1210 | 594:1210 | 594:1210 | 21736.0 / 21734.0 / 21734.0 | 66.0 ; 66.5 ; 66.1 |
| q4_0-mtp2-ctx262144-gen1000 | 248805 | 1550.5 / 1561.8 / 1562.2 | 569:859 | 569:859 | 569:859 | 23524.0 / 23522.0 / 23522.0 | 68.5 ; 69.9 ; 70.0 |
| q4_0-nomtp-ctx262144 | 64211 | 2980.2 / 3004.0 / 3005.2 | None:None | None:None | None:None | 21856.0 / 21856.0 / 21856.0 | 66.7 ; 65.8 ; 67.2 |
| q4_0-nomtp-ctx262144 | 248805 | 1764.1 / 1769.6 / 1768.1 | None:None | None:None | None:None | 21856.0 / 21858.0 / 21858.0 | 67.4 ; 67.5 ; 70.1 |


---
## quality.md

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



---
## evals.md

## Retrieval (25 saved cases, 3 needles each; cases.jsonl sha256 c72900bf583ccb87fd83ab97ca9d2fa285c284ebc3d3bd102c5c720918369130)

| arm | cases | codes recovered | correct associations | prompt tokens min-max | truncated | launched FA kernels (direct K/V = q4_0/q8_0 type arguments) |
|---|---:|---:|---:|---|---|---|
| q4-control | 25/25 | 75/75 | 75/75 | 63919-164921 | 0 | MMA K/V=f16 (converted or f16) ncols1={1,2,4,8}; vec K/V=q4_0 |
| q4-default | 25/25 | 75/75 | 75/75 | 63919-164921 | 0 | MMA K/V=f16 (converted or f16) ncols1={1,2,4,8}; MMA K/V=q4_0 DIRECT ncols1={4,4s}; vec K/V=q4_0 |
| q4-warp | 25/25 | 75/75 | 75/75 | 63919-164921 | 0 | MMA K/V=f16 (converted or f16) ncols1={1,2,4,8}; MMA K/V=q4_0 DIRECT ncols1={2,4,4s} |
| q8-control | 25/25 | 75/75 | 75/75 | 63919-164921 | 0 | MMA K/V=f16 (converted or f16) ncols1={1,2,4,8}; vec K/V=q8_0 |
| q8-default | 25/25 | 75/75 | 75/75 | 63919-164921 | 0 | MMA K/V=f16 (converted or f16) ncols1={1,2,4,8}; MMA K/V=q8_0 DIRECT ncols1={4s,8s}; vec K/V=q8_0 |

- q4-default vs q4-control: 25/25 replies byte-identical; differing case indices: []
- q4-warp vs q4-control: 25/25 replies byte-identical; differing case indices: []
- q8-default vs q8-control: 25/25 replies byte-identical; differing case indices: []

## Code eval (EvalPlus 0.3.1, one greedy sample per task, max 768 new tokens, thinking off, top_k 1)

| arm | dataset | tasks generated | base pass | plus pass (base and plus) | network-isolated scoring | sanitized samples sha256 | launched FA kernels |
|---|---|---:|---:|---:|---|---|---|
| q4-control | humaneval | 164 | 151/164 | 145/164 (88.41%) | False | fd5a92b0a4affde9 | MMA K/V=f16 (converted or f16) ncols1={1,2,4,8}; vec K/V=q4_0 |
| q4-control | mbpp | 378 | 340/378 | 287/378 (75.93%) | False | 42d5bfa40bbf4f62 | MMA K/V=f16 (converted or f16) ncols1={1,2,4,8}; vec K/V=q4_0 |
| q4-default | humaneval | 164 | 151/164 | 145/164 (88.41%) | False | fd5a92b0a4affde9 | MMA K/V=f16 (converted or f16) ncols1={1,2,4,8}; MMA K/V=q4_0 DIRECT ncols1={4}; vec K/V=q4_0 |
| q4-default | mbpp | 378 | 340/378 | 287/378 (75.93%) | False | 42d5bfa40bbf4f62 | MMA K/V=f16 (converted or f16) ncols1={1,2,4,8}; MMA K/V=q4_0 DIRECT ncols1={4}; vec K/V=q4_0 |
| q4-warp | humaneval | 164 | 151/164 | 145/164 (88.41%) | False | fd5a92b0a4affde9 | MMA K/V=f16 (converted or f16) ncols1={1,2,4,8}; MMA K/V=q4_0 DIRECT ncols1={1,2,4} |
| q4-warp | mbpp | 378 | 340/378 | 287/378 (75.93%) | False | 42d5bfa40bbf4f62 | MMA K/V=f16 (converted or f16) ncols1={1,2,4,8}; MMA K/V=q4_0 DIRECT ncols1={1,2,4} |
| q8-control | humaneval | 164 | 152/164 | 146/164 (89.02%) | False | c31af6654ff91f5a | MMA K/V=f16 (converted or f16) ncols1={1,2,4,8}; vec K/V=q8_0 |
| q8-default | humaneval | 164 | 152/164 | 146/164 (89.02%) | False | e89eee7d0693edc7 | MMA K/V=f16 (converted or f16) ncols1={1,2,4,8}; MMA K/V=q8_0 DIRECT ncols1={4s,8s}; vec K/V=q8_0 |
| q8-warp | humaneval | 164 | 152/164 | 146/164 (89.02%) | False | e89eee7d0693edc7 | MMA K/V=f16 (converted or f16) ncols1={1,2,4,8}; MMA K/V=q8_0 DIRECT ncols1={1s,2s,4s,8s} |

| comparison | dataset | identical sanitized solutions | identical raw replies | differing task ids | control-only plus passes | other-only plus passes | exact McNemar p |
|---|---|---:|---:|---|---:|---:|---:|
| q4-default vs q4-control | humaneval | 164/164 | 164/164 | none | 0 | 0 | 1 |
| q4-warp vs q4-control | humaneval | 164/164 | 164/164 | none | 0 | 0 | 1 |
| q4-default vs q4-control | mbpp | 378/378 | 378/378 | none | 0 | 0 | 1 |
| q4-warp vs q4-control | mbpp | 378/378 | 378/378 | none | 0 | 0 | 1 |
| q8-default vs q8-control | humaneval | 162/164 | 162/164 | HumanEval/131, HumanEval/155 | 0 | 0 | 1 |
| q8-warp vs q8-control | humaneval | 162/164 | 162/164 | HumanEval/131, HumanEval/155 | 0 | 0 | 1 |
