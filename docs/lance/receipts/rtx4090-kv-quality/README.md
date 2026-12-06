# KV cache type and output quality: f16, q8_0, q4_0

Qwen3.8 27B, Q4_K_M weights. One RTX 4090 (rented), one build of this branch (commit bde40c1f), 2026-12-05. The three code-generation
runs differ only in `-ctk` / `-ctv`; the perplexity runs also differ in `-ub`, see below.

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

Perplexity and KL divergence: `llama-perplexity`, WikiText-2 test, 6 chunks of 8192 tokens, `-ub 32` (f16, q8_0) and `-ub 4`
(q4_0), against the logits of the f16 run. Logs: `perplexity-f16.txt`, `perplexity-q8_0.txt`, `perplexity-q4_0.txt`.

| KV | PPL / PPL(f16) | mean KLD | 99.9% KLD | same top token | RMS change in token probability |
|---|---|---|---|---|---|
| q8_0 | 1.0056 +/- 0.0012 | 0.0013 +/- 0.0002 | 0.166 | 98.91 +/- 0.07 % | 1.08 +/- 0.17 % |
| q4_0 | 1.0081 +/- 0.0017 | 0.0113 +/- 0.0017 | 1.859 | 97.44 +/- 0.10 % | 2.55 +/- 0.20 % |

The f16 run's own estimate over full windows is PPL 6.1619 +/- 0.1016.

The perplexity runs are not a comparison of the cache type alone: q4_0 ran with `-ub 4`, f16 (the reference) and q8_0 with
`-ub 32`. The micro-batch size changes which kernels run and the order of the arithmetic, so the q4_0 row may include an
effect of the batch size. It was not rerun at a common `-ub`.

Not covered: other models; prompts longer than these benchmark tasks; sampled or thinking-on generation; tool calls. An
earlier run of this branch on an RTX 5090 with `-c 262144` and no `--seed` gave HumanEval+ 145 (q4_0) and 146 (q8_0); the
spread between runs on different cards and settings is larger than the spread between cache types within this run.

`SHA256SUMS-samples.txt` lists the hashes of the raw and sanitized sample files of the six runs.
