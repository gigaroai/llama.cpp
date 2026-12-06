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
ran). In rebase-20261206/ "control" is upstream at 2ed8d0971, the base of lance-v2, and "lance-v2" is the code
of this branch (its README says how to find the commit); the section below does not apply to it.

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
| turing-exact/q8-override32-68329ca96.tsv | q8_0 with `GGML_CUDA_FA_Q8_MMA_MAX_QUERIES=32` against control, head size 256 with 16-33 queries (29, 30, 31 direct), head size 128 with 28-33, two row counts, two passes: time and bit-identity; the table entry 10 says is not here was added after that entry was written | RTX 8000 | 2026-12-03 | 68329ca96 | 9, 10 |
| turing-exact/h2h-3f5ba07da.tsv | as built against control before head size 64 was switched off on Turing: head sizes 256, 128 and 64, q8_0 and q4_0, 1-33 queries, 8192 and 131072 rows, two passes: time, bit-identity, kernels (cand = this branch) | RTX 8000 | 2026-12-03 | 3f5ba07da (71fd4508e and one file outside the code) | 9, 11 |
| turing-exact/head64-counts-3f5ba07da.tsv | head size 64, every query count from 1 to 33 at 8192 rows, q8_0 and q4_0: output hash of control and of this branch | RTX 8000 | 2026-12-03 | 3f5ba07da | 11 |
| turing-exact/head64-error-3f5ba07da.tsv | head size 64 (and two shapes of head size 128): error of control, of this branch and of this branch with the direct load off against a double-precision reference, number of differing elements | RTX 8000 | 2026-12-03 | 3f5ba07da | 11 |
| turing-exact/h2h-459c0d3e8.tsv | the same 96 shapes as h2h-3f5ba07da.tsv as built with head size 64 switched off on Turing: bit-identical in 96 of 96, head size 64 uses the conversion | RTX 8000 | 2026-12-03 | 459c0d3e8 | 9, 11 |
| turing-exact/head64-grid-459c0d3e8.tsv | 24 shapes (head sizes 64, 128, 256): kernel instance, block size, shared memory and stream-k grid of control's FP16 instance and of the direct instance (direct load forced by the overrides where it is off), and whether the results are bit-identical | RTX 8000 | 2026-12-03 | 459c0d3e8 | 12 |
| turing-exact/head64-old-trees-459c0d3e8.tsv | head size 64: output hash and kernel of control, of this branch's direct load, of upstream 785322d1 and of the previous implementation of this kernel on 785322d1 (default, with overrides, direct load off) | RTX 8000 | 2026-12-03 | 459c0d3e8 | 12 |
| rtx4090-exact/sweep-summary.tsv, sweep-head{256,128,64}-8192rows-{3f5ba07da,459c0d3e8}.tsv | as built against control, every query count 1-128 at 8192 rows, q8_0 and q4_0: bit-identity and the kernel that ran. Not identical at 33-48 (all head sizes) and 65-112 (head sizes 128 and 64) | RTX 4090 | 2026-12-03 | 3f5ba07da, 459c0d3e8 | 13 |
| rtx4090-exact/timing-head256-two-passes-3f5ba07da.tsv | head size 256, eleven query counts at 32768 and 131072 rows, two passes: time and bit-identity | RTX 4090 | 2026-12-03 | 3f5ba07da | 13 |
| rtx4090-exact/head64-error-vs-double-reference-459c0d3e8.tsv | head size 64: error of control and of this branch against a double-precision reference | RTX 4090 | 2026-12-03 | 459c0d3e8 | 13 |
| rtx4090-exact/flash-attn-ext.tsv | FLASH_ATTN_EXT pass counts, control and four switch arms, both commits | RTX 4090 | 2026-12-03 | 3f5ba07da, 459c0d3e8 | 13 |
| rtx4090-exact/decode.tsv, code-eval.tsv, perplexity.tsv | Qwen3.8 27B Q4_K_M: generation speed and text identity at 64K and 249K prompt tokens; HumanEval+ (q8_0, q4_0) and MBPP+ (q4_0) reply identity; perplexity and KL divergence at batch sizes 1, 40 and 64 | RTX 4090 | 2026-12-03 | 3f5ba07da | 5, 13 |
| rtx4090-limit32/sweep-summary.tsv, sweep-head{256,128,64}-8192rows.tsv, sweep-1to40-32768-131072rows.tsv | as built with the limit of 32 against control: every query count 1-128 at 8192 rows for head sizes 256, 128, 64 and every count 1-40 at 32768 and 131072 rows for head sizes 256 and 128, q8_0 and q4_0: bit-identical at every count; kernel that ran | RTX 4090 | 2026-12-03 | 106b7f3a9 | 14 |
| rtx4090-limit32/timing-summary.tsv, timing-two-passes.tsv | 4, 16, 32, 33 queries, three row counts, three head sizes, both types, two passes: time against control | RTX 4090 | 2026-12-03 | 106b7f3a9 | 14 |
| rtx4090-limit32/override-max-queries-128.tsv | both `MAX_QUERIES` overrides at 128, head size 128, 40 and 64 queries: direct kernel, time, bit-identity | RTX 4090 | 2026-12-03 | 106b7f3a9 | 13, 14 |
| rtx4090-limit32/flash-attn-ext.tsv | FLASH_ATTN_EXT pass counts, control and four switch arms | RTX 4090 | 2026-12-03 | 106b7f3a9 | 14 |
| rtx4090-limit32/decode.tsv, code-eval.tsv, perplexity.tsv | Qwen3.8 27B Q4_K_M: generation speed and text identity at 64K and 249K prompt tokens with and without speculative decoding and with scripts/hiperf; HumanEval+ (q4_0, q8_0) and MBPP+ (q4_0) reply identity; perplexity and KL divergence for q4_0 and q8_0 at batch sizes 1, 16, 32, 40, 64 with logits identity | RTX 4090 | 2026-12-03 | 106b7f3a9 | 14 |
| turing-exact/h2h-106b7f3a9.tsv, flash-attn-ext-106b7f3a9.tsv | the 96 shapes as built against control and the FLASH_ATTN_EXT pass counts in control and five switch arms | RTX 8000 | 2026-12-03 | 106b7f3a9 | 14 |
| rebase-20261206/README.md | what was run on the 2026-12-06 base, the summary tables, and what was not run | RTX 4090, RTX 8000 | 2026-12-06 | lance-v2 | 14 |
| rebase-20261206/tests.tsv | FLASH_ATTN_EXT pass counts of control and lance-v2, and the full suite for lance-v2 | RTX 4090, RTX 8000 | 2026-12-06 | lance-v2 | 14 |
| rebase-20261206/identity-summary.tsv | per head size, type and row count: counts bit-identical to control, and the kernel lance-v2 ran at each count | RTX 4090, RTX 8000 | 2026-12-06 | lance-v2 | 14 |
| rebase-20261206/sweep-8192rows.tsv | query counts 1-34, 36, 40, 48, 64, 96, 128 at 8192 rows, three head sizes, q8_0 and q4_0: kernel, bit-identity, time against control | RTX 4090, RTX 8000 | 2026-12-06 | lance-v2 | 14 |
| rebase-20261206/depth-two-passes.tsv | 1, 4, 8, 16, 28, 32 queries at 32768 and 131072 rows, two passes: kernel, bit-identity, time against control | RTX 4090, RTX 8000 | 2026-12-06 | lance-v2 | 14 |
| rebase-20261206/decode.tsv | Qwen3.8 27B Q4_K_M, q4_0 K/V, speculative decoding on: generation speed and reply hashes at 64K and 249K (RTX 4090) and 64K (RTX 8000) prompt tokens | RTX 4090, RTX 8000 | 2026-12-06 | lance-v2 | 5, 14 |

## Commit ids in these records

The commit ids in the tables above, in the file names and in docs/lance/DECISIONS.md name builds of this branch
as it was before publication. The published commits have other ids, because author, date and credit line were
set when the branch was prepared for release; the files are the same. The tree id identifies the content and can
be compared with `git log --format='%T %h %s'`. Ids of upstream llama.cpp (0df40737, 785322d1) are unaffected.

| id in the records | tree | commit of this branch |
|---|---|---|
| b5ee7fd72 | df41bbf01361 | tests: add FLASH_ATTN_EXT cases for q8_0 and q4_0 KV loaded directly on CUDA |
| 9352d275a | a075382283d2 | tests: add FLASH_ATTN_EXT cases for staged and prefetched q8_0 KV on CUDA |
| bab5e4fac | 08ee70b213ce | scripts: add lance-warp to run a command with the MMA FA kernel in place of the vec kernel |
| b20214aea | 8ee6672c40b1 | docs: add the decision records of the direct quantized K/V load in the CUDA MMA FA kernel |
| 264f7f0bc | 612f5f952e66 | ggml-cuda: limit the direct q8_0/q4_0 K/V load with head size 256 |
| 68329ca96 | 668054f124a8 | docs: remove the first head-to-head tables from the LANCE receipts |
| 71fd4508e | 1621e01cb496 | docs: record the measurement of 29 to 31 queries for the Turing q8_0 limit |
| 3f5ba07da | 1d6de9184c41 | the tree of 71fd4508e plus the file `.gitea/publication.json`; not a commit of this branch |
| 459c0d3e8 | b51238d6ae3a | ggml-cuda: use the conversion for quantized K/V with head size 64 on Turing |
| 106b7f3a9 | f8a17d402956 | the tree of "ggml-cuda: limit the direct q8_0/q4_0 K/V load to 32 queries from Ampere" plus the file `.gitea/publication.json`; not a commit of this branch |
