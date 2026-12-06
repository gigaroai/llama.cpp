# KV cache type and output quality: f16, q8_0, q4_0

Qwen3.8 27B, Q4_K_M weights. One RTX 4090 (rented), one build of this branch (commit bde40c1f), 2026-12-05. The three code-generation
runs differ only in `-ctk` / `-ctv`.

Server for every run: `llama-server -m <model> -c 32768 --seed 1234 -t 8 -tb 8 -fa on --spec-type draft-mtp
--spec-draft-n-max 2 -ctk <type> -ctv <type>`, one slot. The context is 32768 so that the f16 cache fits the card.

Code generation: EvalPlus 0.3.1, HumanEval+ (164 tasks) and MBPP+ (378 tasks), one greedy sample per task, thinking off,
top_k 1, at most 768 new tokens. "base" counts the original tests, "+" the extended ones.

| KV | HumanEval base | HumanEval+ | MBPP base | MBPP+ |
|---|---|---|---|---|
| f16 | 154/164 | 147/164 (89.63%) | 343/378 | 289/378 (76.46%) |
| q8_0 | 153/164 | 147/164 (89.63%) | 340/378 | 287/378 (75.93%) |
| q4_0 | 152/164 | 147/164 (89.63%) | 339/378 | 288/378 (76.19%) |

| comparison | dataset | identical solutions | both pass | first only | second only | both fail | McNemar p |
|---|---|---|---|---|---|---|---|
| f16 vs q8_0 | humaneval | 133/164 | 147 | 0 | 0 | 17 | 1.0000 |
| f16 vs q8_0 | mbpp | 264/378 | 286 | 3 | 1 | 88 | 0.6250 |
| f16 vs q4_0 | humaneval | 101/164 | 146 | 1 | 1 | 16 | 1.0000 |
| f16 vs q4_0 | mbpp | 191/378 | 283 | 6 | 5 | 84 | 1.0000 |
| q8_0 vs q4_0 | humaneval | 100/164 | 146 | 1 | 1 | 16 | 1.0000 |
| q8_0 vs q4_0 | mbpp | 188/378 | 283 | 4 | 5 | 86 | 1.0000 |

"identical solutions" compares the sanitized solution text of the two runs task by task. The p value is an exact two-sided
McNemar test on the tasks where exactly one of the two runs passes.

Perplexity and KL divergence: `llama-perplexity`, WikiText-2 test, 6 chunks of 8192 tokens, `-b 2048`, run 2026-12-06 on a
second rented RTX 4090 with the same commit. Each quantized run is compared with the logits of an f16 run that used the
same `-ub`. Every log starts with its command line.

| run | against | mean KLD | 99.9% KLD | same top token | RMS change in token probability | log |
|---|---|---|---|---|---|---|
| q8_0, `-ub 32` | f16, `-ub 32` | 0.0013 +/- 0.0002 | 0.166 | 98.91 +/- 0.07 % | 1.08 +/- 0.17 % | `perplexity-A_q8_0_ub32.txt` |
| q4_0, `-ub 32` | f16, `-ub 32` | 0.0114 +/- 0.0019 | 1.621 | 97.42 +/- 0.10 % | 2.42 +/- 0.18 % | `perplexity-A_q4_0_ub32.txt` |
| q8_0, `-ub 4` | f16, `-ub 4` | 0.0021 +/- 0.0006 | 0.155 | 98.92 +/- 0.07 % | 1.34 +/- 0.21 % | `perplexity-B_q8_0_ub4.txt` |
| q4_0, `-ub 4` | f16, `-ub 4` | 0.0121 +/- 0.0019 | 1.941 | 97.45 +/- 0.10 % | 2.63 +/- 0.20 % | `perplexity-B_q4_0_ub4.txt` |
| f16, `-ub 4` | f16, `-ub 32` | 0.0015 +/- 0.0003 | 0.102 | 99.00 +/- 0.06 % | 0.90 +/- 0.09 % | `perplexity-ctl_f16_ub4_vs_A.txt` |
| f16, `-ub 32`, repeated | f16, `-ub 32` | 0.0000 | 0.00005 | 100.00 % | 0.00 % | `perplexity-ctl_f16_ub32_repeat_vs_A.txt` |

The f16 runs' own estimates over full windows: PPL 6.1619 +/- 0.1016 (`-ub 32`, `perplexity-A_f16_ub32.txt`) and 6.1592 +/-
0.1015 (`-ub 4`, `perplexity-B_f16_ub4.txt`).

The tool's "Mean PPL(Q)/PPL(base)" line is not used here: the repeated f16 run has identical logits (KLD 0) and still
prints 1.0057, so that ratio carries an offset of its own. Read against the repeated run, perplexity changes by -0.02% for
q8_0 and +0.19% for q4_0 at `-ub 32`.

Not covered: other models; prompts longer than these benchmark tasks; sampled or thinking-on generation; tool calls. An
earlier run of this branch on an RTX 5090 with `-c 262144` and no `--seed` gave HumanEval+ 145 (q4_0) and 146 (q8_0); the
spread between runs on different cards and settings is larger than the spread between cache types within this run.

`SHA256SUMS-samples.txt` lists the hashes of the raw and sanitized sample files of the six runs.
