# LANCE: receipts

The measurements that [DECISIONS.md](../DECISIONS.md) cites, as the summary tables of each run. Raw outputs
(logits, model replies, binaries, full logs) are not included. Edits made to the files: machine names, paths,
internal run labels, GPU serial ids and the lines about the rented machines were removed, trailing whitespace
was removed (in rtx4090-staging/agreement.tsv and rtx5090-model/decode-cells.tsv that drops empty cells at
the end of a row), and r1-model/results.md was cut down to its tables. The README files inside the
directories were written for the run directories and also name files that are not included here.

Terms used in the files: "control" / "ctl" is upstream at 0df40737, "ours" is this branch at the commit named
below, "default" / "ours_def" / "ours_on" has no environment variable set, "warp" / "ours_rr" has
`GGML_CUDA_FA_MMA_REROUTE_VEC=1` (what the wrapper script in `scripts/` sets), "off" has the direct load switched off,
"theirs" is ggml-org/llama.cpp PR 31802 at b2b08877. "r1" is the first four commits of this branch. Times
are UTC. The commit column names the commit of this branch that was measured (0df40737 where only control
ran).

| file | what it is | card | date | commit | backs entry |
|---|---|---|---|---|---|
| r1-perf/cases.txt | the 40 `test-backend-ops perf` cases of the first timing, by id | - | 2026-12-02 | b5ee7fd72 | background |
| r1-perf/table-rtx4090.tsv | time per case, direct load on / off / control, two passes, kernel launched | RTX 4090 | 2026-12-02 | b5ee7fd72 | background |
| r1-perf/table-rtx8000.tsv | the same on Turing | RTX 8000 | 2026-12-02 | b5ee7fd72 | background (Turing limits) |
| r1-model/results.md | Qwen3.5 27B Q4_K_M, 8K-64K prompt tokens, direct load on / off: speed and whether the text is identical (the reroute was the default in r1) | RTX 8000 | 2026-12-02 | b5ee7fd72 | 1 |
| r1-diverge/kern_results.json | single ops, on / off: error against a double-precision reference, kernels, output hashes | RTX 8000 | 2026-12-02 | b5ee7fd72 | 1 |
| r1-diverge/kern1_results.json | 1-query ops: quantized K/V in the MMA kernel against the same values given as f16 | RTX 8000 | 2026-12-02 | b5ee7fd72 | 1 |
| r1-diverge/kern_up_results.json | the same shapes with control | RTX 8000 | 2026-12-02 | 0df40737 | 1 |
| r1-diverge/ppl_runs.json | perplexity runs (WikiText-2), on / off, f16 / q8_0 / q4_0 K/V | RTX 8000 | 2026-12-02 | b5ee7fd72 | 1 |
| r1-diverge/ppl_kld.json | KL divergence between those runs | RTX 8000 | 2026-12-02 | b5ee7fd72 | 1 |
| r1-h2h/summary.txt | counts of the single-op comparison with PR 31802 | RTX 8000 | 2026-12-02 | b5ee7fd72 | background |
| r1-h2h/verdict-rtx8000.txt | the same per shape, as text | RTX 8000 | 2026-12-02 | b5ee7fd72 | background |
| r1-h2h/timing-rtx8000.tsv | median time per shape and arm, kernel launched | RTX 8000 | 2026-12-02 | b5ee7fd72 | background |
| r1-h2h/agreement-rtx8000.tsv | bit-identity and NMSE between the arms | RTX 8000 | 2026-12-02 | b5ee7fd72 | background |
| r1-h2h/memory-rtx8000.tsv | peak memory at 250112 rows per arm | RTX 8000 | 2026-12-02 | b5ee7fd72 | background |
| turing-prefetch/table.tsv | L2 prefetch on / off, three pairs per shape, q8_0, head size 256 | RTX 8000 | 2026-12-02 | 9352d275a | 3 |
| turing-prefetch/tests.txt | FLASH_ATTN_EXT pass counts per switch arm | RTX 8000 | 2026-12-02 | 9352d275a | 3 |
| rtx4090-staging/README.txt | arms and passes of the staging run | RTX 4090 | 2026-12-02 | 9352d275a | 2 |
| rtx4090-staging/verdict.txt | staging on / off per shape, comparison with PR 31802, kernels, memory, agreement | RTX 4090 | 2026-12-02 | 9352d275a | 2 |
| rtx4090-staging/timing.tsv | median time per shape, arm and pass | RTX 4090 | 2026-12-02 | 9352d275a | 2 |
| rtx4090-staging/agreement.tsv | bit-identity and NMSE between the arms | RTX 4090 | 2026-12-02 | 9352d275a | 2 |
| rtx4090-staging/memory.tsv | peak memory at 250112 rows per arm | RTX 4090 | 2026-12-02 | 9352d275a | 2 |
| rtx4090-staging/correctness.txt | FLASH_ATTN_EXT pass counts per arm | RTX 4090 | 2026-12-02 | 9352d275a | 2 |
| rtx4090-full/README.txt | trees, arms and files of the run | RTX 4090 | 2026-12-03 | bab5e4fac | 1, 4, 5 |
| rtx4090-full/SUMMARY.txt | all results of the run as text, with its limits | RTX 4090 | 2026-12-03 | bab5e4fac | 1, 4, 5 |
| rtx4090-full/verdict.txt | single ops: q4_0 limit raised, default against reroute, PR 31802, per shape | RTX 4090 | 2026-12-03 | bab5e4fac | 1, 4 |
| rtx4090-full/timing.tsv | median time per shape, arm and pass (100 shapes, 6 arms) | RTX 4090 | 2026-12-03 | bab5e4fac | 1, 4, 5 |
| rtx4090-full/agreement.tsv | bit-identity and NMSE between the arms | RTX 4090 | 2026-12-03 | bab5e4fac | 4, 5 |
| rtx4090-full/memory.tsv | peak memory at 250112 rows per arm | RTX 4090 | 2026-12-03 | bab5e4fac | 4 |
| rtx4090-full/correctness.txt | FLASH_ATTN_EXT pass counts, 7 switch arms | RTX 4090 | 2026-12-03 | bab5e4fac | 5 |
| rtx4090-full/model-summary.txt | Qwen3.8 27B Q4_K_M, q4_0 K/V, 64K-249K prompt tokens, speculative decoding on: speed and text hashes per arm | RTX 4090 | 2026-12-03 | bab5e4fac | 1, 5 |
| rtx4090-full/model-table.tsv | the same as a table | RTX 4090 | 2026-12-03 | bab5e4fac | 1, 5 |
| rtx4090-full/model-summary-nospec.txt | the same without speculative decoding, 64K and 249K | RTX 4090 | 2026-12-03 | bab5e4fac | 1 |
| rtx4090-full/model-table-nospec.tsv | the same as a table | RTX 4090 | 2026-12-03 | bab5e4fac | 1 |
| rtx4090-full/quality.tsv | perplexity and KL divergence, batch sizes 1 and 4, kernels launched | RTX 4090 | 2026-12-03 | bab5e4fac | 1, 5 |
| rtx4090-full/quality-runs.json | the perplexity runs behind quality.tsv | RTX 4090 | 2026-12-03 | bab5e4fac | 1, 5 |
| rtx4090-full/quality-kld.json | the KL-divergence pairs behind quality.tsv | RTX 4090 | 2026-12-03 | bab5e4fac | 1, 5 |
| rtx4090-full/kernels-full.json | kernels launched per process | RTX 4090 | 2026-12-03 | bab5e4fac | 1, 5 |
| rtx5090-model/README.md | arms, method and files of the whole-model run | RTX 5090 | 2026-12-03 | bab5e4fac | 5 |
| rtx5090-model/identity-summary.txt | the count "773 of 775 identical" and its exceptions | RTX 5090 | 2026-12-03 | bab5e4fac | 5 |
| rtx5090-model/identity.tsv | every default-against-control and reroute-against-control comparison | RTX 5090 | 2026-12-03 | bab5e4fac | 5 |
| rtx5090-model/correctness.txt | FLASH_ATTN_EXT counts and the identity verdict as text | RTX 5090 | 2026-12-03 | bab5e4fac | 5 |
| rtx5090-model/decode.md | decode speed per configuration and depth | RTX 5090 | 2026-12-03 | bab5e4fac | 5 |
| rtx5090-model/decode-cells.tsv | the same per cell | RTX 5090 | 2026-12-03 | bab5e4fac | 5 |
| rtx5090-model/decode.tsv | one row per decode measurement, with reply hashes | RTX 5090 | 2026-12-03 | bab5e4fac | 5 |
| rtx5090-model/quality.md | perplexity and KL divergence for q4_0 and q8_0, kernels launched | RTX 5090 | 2026-12-03 | bab5e4fac | 5 |
| rtx5090-model/evals.md | retrieval and HumanEval+ / MBPP+ results per arm | RTX 5090 | 2026-12-03 | bab5e4fac | 5 |
| rtx5090-model/coding-per-item.tsv | per task: reply identical to control or not, passed or not | RTX 5090 | 2026-12-03 | bab5e4fac | 5 |
| rtx5090-model/retrieval-per-item.tsv | per retrieval case: hits and reply hash | RTX 5090 | 2026-12-03 | bab5e4fac | 5 |
| rtx5090-model/kernels.md | kernels launched per logged process | RTX 5090 | 2026-12-03 | bab5e4fac | 5 |
| rtx5090-model/versions.txt | driver, toolkit, compiler, CPU | RTX 5090 | 2026-12-03 | bab5e4fac | 5 |
| rtx5090-model/commands.txt | the command lines of the run | RTX 5090 | 2026-12-03 | bab5e4fac | 5 |
| rtx5090-limits/capcheck.txt | head size 256, 16-128 queries: time default / control and bit-identity | RTX 5090 | 2026-12-03 | b20214aea | 6 |
| rtx5090-limits/capcheck.tsv | the same as a table | RTX 5090 | 2026-12-03 | b20214aea | 6 |
| rtx5090-limits/h2h-capcheck.tsv | the runs behind capcheck | RTX 5090 | 2026-12-03 | b20214aea | 6 |
| rtx5090-limits/h2h-summary.txt | text summary of every single-op series of the run, with kernels | RTX 5090 | 2026-12-03 | b20214aea | 6, 7 |
| rtx5090-limits/h2h-c-sweep-q8.tsv | every query count 1-128, head size 256, q8_0, default against control | RTX 5090 | 2026-12-03 | b20214aea | 6 |
| rtx5090-limits/h2h-c-sweep-q4.tsv | the same for q4_0 | RTX 5090 | 2026-12-03 | b20214aea | 6 |
| rtx5090-limits/h2h-c-sweep-hs128.tsv | the same for head size 128 | RTX 5090 | 2026-12-03 | b20214aea | 6 |
| rtx5090-limits/h2h-c-sweep-hs64.tsv | the same for head size 64 | RTX 5090 | 2026-12-03 | b20214aea | 6 |
| rtx5090-limits/h2h-c-small.tsv | the same for head size 256 with 1 K/V head | RTX 5090 | 2026-12-03 | b20214aea | 6 |
| rtx5090-limits/h2h-c-arms.tsv | q8_0, the differing shapes under each switch (limit 64, staging off, direct load off) | RTX 5090 | 2026-12-03 | b20214aea | 6, 7 |
| rtx5090-limits/h2h-c-arms-q4.tsv | the same for q4_0 | RTX 5090 | 2026-12-03 | b20214aea | 6 |
| rtx5090-limits/h2h-b2a-q8.tsv | q8_0, 64-129 queries at three row counts, default against control | RTX 5090 | 2026-12-03 | b20214aea | 6 |
| rtx5090-limits/h2h-b2a-q4.tsv | the same for q4_0 | RTX 5090 | 2026-12-03 | b20214aea | 6 |
| rtx5090-limits/h2h-b2a-causal.tsv | the same with a causal mask | RTX 5090 | 2026-12-03 | b20214aea | 6 |
| rtx5090-limits/h2h-b1-timing.tsv | q4_0, 16 / 64 / 128 queries: default, limit 4 and control, two passes | RTX 5090 | 2026-12-03 | b20214aea | 4, 6 |
| rtx5090-limits/h2h-b1-timing-hs64.tsv | the same for head size 64 | RTX 5090 | 2026-12-03 | b20214aea | 4, 6 |
| rtx5090-limits/gridprobe.jsonl | grid, block and shared memory of the kernels in the differing shapes | RTX 5090 | 2026-12-03 | b20214aea | 6 |
| rtx5090-limits/nmse.jsonl | error against a double-precision reference, default and control | RTX 5090 | 2026-12-03 | b20214aea | 6 |
| rtx5090-limits/old-rows.jsonl | the differing shapes with the previous implementation and upstream 785322d1 | RTX 5090 | 2026-12-03 | b20214aea | 6 |
| rtx5090-limits/old-source.json | commits and trees of that comparison | RTX 5090 | 2026-12-03 | b20214aea | 6 |
| rtx5090-limits/old-fa.json | FLASH_ATTN_EXT counts of the previous implementation | RTX 5090 | 2026-12-03 | b20214aea | 6 |
| rtx5090-limits/fa-summary.json | FLASH_ATTN_EXT pass counts per arm | RTX 5090 | 2026-12-03 | b20214aea | 6 |
| rtx5090-limits/fa-summary-yolo.json | the same with the reroute and both limits at 4096 | RTX 5090 | 2026-12-03 | b20214aea | 6 |
| rtx5090-limits/codegen.md | HumanEval+ with q8_0 K/V: control twice, default, and the run of the day before | RTX 5090 | 2026-12-03 | b20214aea | 7 |
| rtx5090-limits/codegen-per-task.tsv | per task: reply hash and first prompt batch per run | RTX 5090 | 2026-12-03 | b20214aea | 7 |
| rtx5090-limits/decode.md | decode speed at 64K-249K prompt tokens with and without speculative decoding | RTX 5090 | 2026-12-03 | b20214aea | 1, 5 |
| rtx5090-limits/decode-cells.tsv | the same per cell | RTX 5090 | 2026-12-03 | b20214aea | 1, 5 |
| rtx5090-limits/quality.md | perplexity and KL divergence at batch sizes 1, 4 and 64 | RTX 5090 | 2026-12-03 | b20214aea | 5 |
| rtx5090-limits/plain-defaults-result.json | control with f16 K/V and 262144 context does not fit in 32 GB | RTX 5090 | 2026-12-03 | 0df40737 | background |
| turing-head/summary.txt | check of the head on Turing: FLASH_ATTN_EXT per arm, single ops against control and against the commit before | RTX 8000 | 2026-12-03 | 264f7f0bc | 3, 6 |
| turing-head/fa-arms.tsv | FLASH_ATTN_EXT pass counts per arm | RTX 8000 | 2026-12-03 | 264f7f0bc | 3, 6 |
| turing-head/h2h.tsv | single ops, head sizes 256 and 128, q8_0 and q4_0, 1-32 queries, 8192 and 131072 rows: time and bit-identity | RTX 8000 | 2026-12-03 | 264f7f0bc | 3, 6 |
| turing-limit/q8-direct-vs-control.tsv | q8_0, direct load (`GGML_CUDA_FA_Q8_MMA_MAX_QUERIES=32`) against control: head size 256 with 16-32 queries, head size 128 with 24 and 32, three row counts, two passes: time and bit-identity | RTX 8000 | 2026-12-03 | 264f7f0bc | 9 |
