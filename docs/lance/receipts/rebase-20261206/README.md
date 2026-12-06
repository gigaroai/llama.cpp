# lance-v2: the checks on the new base, 2026-12-06

lance-v2 is lance-v1 replayed onto upstream llama.cpp master of 2026-12-06 with no change to our code. All 16
code commits applied without a conflict; no file of the CUDA flash-attention code (`ggml/src/ggml-cuda/fattn*`,
`ggml/src/ggml-cuda/template-instances/`) changed upstream between the two bases. Because the measurements
behind the limits were taken on the old base, we ran them again on the new one.

- control: upstream llama.cpp 2ed8d0971bdc7b488dd58d21fd6ce1a0dc2b5737 (2026-12-06), the base of lance-v2.
- lance-v2: the code of this branch. On a checkout of lance-v2, `git log -1 --format=%h -- ggml src tests scripts`
  names its last commit that changes the code; the commits after it change only `docs/lance/`, `README.md`
  and `.gitea/`. The builds we measured had the same files outside those three paths.
- Cards: a rented RTX 4090 (driver 595.112.07) and a Quadro RTX 8000 (driver 570.195.03), CUDA toolkit
  12.8.93 on both. Builds with `-DGGML_CUDA=ON -DCMAKE_BUILD_TYPE=Release` and
  `-DCMAKE_CUDA_ARCHITECTURES` set to the card's architecture only (89-real, 75-real).
- No environment variable set in any run: everything here is the default mode.

## Tests

`test-backend-ops test -b CUDA0 -o FLASH_ATTN_EXT`, and the full suite without `-o`. Every run: exit code 0,
2/2 backends passed, no FAIL line. File: `tests.tsv`.

| card | FLASH_ATTN_EXT, control | FLASH_ATTN_EXT, lance-v2 | full suite, lance-v2 |
|---|---|---|---|
| RTX 4090 | 4643/4643 | 4669/4669 | 22701/22701 |
| Quadro RTX 8000 | 4643/4643 | 4669/4669 | 22707/22707 |

The 26 extra FLASH_ATTN_EXT cases are the ones this branch adds. The full-suite totals differ between the cards
because some cases depend on the architecture. The full suite was not run for control.

## Single attention ops: bit-identity and time

One FLASH_ATTN_EXT op per run, lance-v2 against control. K/V layouts: head size 256 with
4 K/V heads and 6 query heads each; head sizes 128 and 64 with 8 K/V heads and 4 query heads each. Bit-identity
compares the sha256 of the raw f32 output. Time is the median of up to 200 timed graph computes, as a ratio
lance-v2 / control.

- 8,192 K/V rows, every query count from 1 to 34 and 36, 40, 48, 64, 96, 128; one pass; 720 runs per card (with
  a third arm that is not part of lance-v2). File: `sweep-8192rows.tsv`.
- 32,768 and 131,072 K/V rows, 1, 4, 8, 16, 28 and 32 queries; two passes; 432 runs per card (same note). File:
  `depth-two-passes.tsv`.
- `identity-summary.tsv`: per card, head size, type and row count, the counts that are bit-identical and the
  kernel lance-v2 ran at each count (vec, direct load, or upstream's conversion).

Result: lance-v2 is bit-identical to control at every count measured, on both cards, in every pass. The direct
load runs exactly where the limits listed in DECISIONS.md entry 14 put it:

| card | head size | type | direct load at (8,192 rows) |
|---|---|---|---|
| RTX 4090 | 64, 128, 256 | q4_0, q8_0 | 3-32 queries |
| Quadro RTX 8000 | 256 | q8_0 | 2-28 |
| Quadro RTX 8000 | 128 | q8_0 | 2-32 |
| Quadro RTX 8000 | 128, 256 | q4_0 | 2-4 |
| Quadro RTX 8000 | 64 | q4_0, q8_0 | none (conversion) |

Time lance-v2 / control, min-max per shape. "direct" is over the counts where lance-v2 ran the direct load;
"other" is over the rest, where both run the same upstream code.

| card | head size | type | K/V rows | direct | other |
|---|---|---|---|---|---|
| RTX 4090 | 256 | q4_0 | 8,192 | 0.48-0.84 | 1.00-1.00 |
| RTX 4090 | 256 | q8_0 | 8,192 | 0.61-0.90 | 0.95-1.01 |
| RTX 4090 | 128 | q4_0 | 8,192 | 0.40-0.64 | 0.99-1.00 |
| RTX 4090 | 128 | q8_0 | 8,192 | 0.52-0.75 | 0.99-1.00 |
| RTX 4090 | 64 | q4_0 | 8,192 | 0.46-0.67 | 1.00-1.00 |
| RTX 4090 | 64 | q8_0 | 8,192 | 0.61-0.82 | 0.99-1.00 |
| RTX 4090 | 256 | q4_0 | 32,768 / 131,072 | 0.17-0.71 / 0.19-0.68 | 1.00-1.01 / 1.00-1.00 |
| RTX 4090 | 256 | q8_0 | 32,768 / 131,072 | 0.21-0.61 / 0.22-0.57 | 0.99-1.00 / 1.00-1.00 |
| RTX 4090 | 128 | q4_0 | 32,768 / 131,072 | 0.14-0.39 / 0.19-0.40 | 1.00-1.00 / 0.99-1.00 |
| RTX 4090 | 128 | q8_0 | 32,768 / 131,072 | 0.12-0.38 / 0.21-0.33 | 0.98-1.00 / 0.99-1.00 |
| RTX 4090 | 64 | q4_0 | 32,768 / 131,072 | 0.23-0.51 / 0.12-0.41 | 1.00-1.00 / 1.00-1.01 |
| RTX 4090 | 64 | q8_0 | 32,768 / 131,072 | 0.18-0.45 / 0.23-0.37 | 1.00-1.00 / 1.01-1.02 |
| Quadro RTX 8000 | 256 | q4_0 | 8,192 | 0.50-0.57 | 0.98-1.00 |
| Quadro RTX 8000 | 256 | q8_0 | 8,192 | 0.41-0.93 | 1.00-1.00 |
| Quadro RTX 8000 | 128 | q4_0 | 8,192 | 0.33-0.47 | 0.96-1.01 |
| Quadro RTX 8000 | 128 | q8_0 | 8,192 | 0.32-0.76 | 0.99-1.00 |
| Quadro RTX 8000 | 64 | q4_0 | 8,192 | - | 0.98-1.02 |
| Quadro RTX 8000 | 64 | q8_0 | 8,192 | - | 0.96-1.02 |
| Quadro RTX 8000 | 256 | q4_0 | 32,768 / 131,072 | 0.49-0.50 / 0.49-0.49 | 0.99-1.00 / 0.99-1.00 |
| Quadro RTX 8000 | 256 | q8_0 | 32,768 / 131,072 | 0.37-0.90 / 0.36-0.90 | 1.00-1.00 / 1.00-1.00 |
| Quadro RTX 8000 | 128 | q4_0 | 32,768 / 131,072 | 0.26-0.27 / 0.25-0.25 | 1.00-1.00 / 0.99-1.00 |
| Quadro RTX 8000 | 128 | q8_0 | 32,768 / 131,072 | 0.25-0.76 / 0.23-0.75 | 1.00-1.00 / 1.00-1.00 |
| Quadro RTX 8000 | 64 | q4_0 | 32,768 / 131,072 | - | 0.99-1.00 / 1.00-1.00 |
| Quadro RTX 8000 | 64 | q8_0 | 32,768 / 131,072 | - | 0.99-1.00 / 0.99-1.00 |

So no count where lance-v2 runs the direct load was slower than control. On the Quadro RTX 8000 the Turing
limits keep many counts on upstream's conversion; there lance-v2 runs the same code as control, which is what
those limits are for.

## Whole model

Qwen3.8 27B, Q4_K_M weights, `-fa on -ctk q4_0 -ctv q4_0 --spec-type draft-mtp --spec-draft-n-max 2`, one slot,
400 tokens greedy after the prompt, a fresh server per arm and repeat, two repeats. File: `decode.tsv` (tokens
per second, draft acceptance and the first 12 hex digits of the sha256 of each reply).

| card | context | prompt tokens | control, tokens/s | lance-v2, tokens/s | speed-up | reply identical to control's |
|---|---|---|---|---|---|---|
| RTX 4090 | 262,144 | 64,211 | 58.91, 58.76 | 76.43, 76.62 | x1.30 | yes, both repeats |
| RTX 4090 | 262,144 | 248,805 | 32.13, 32.14 | 63.16, 63.21 | x1.97 | yes, both repeats |
| Quadro RTX 8000 | 131,072 | 64,211 | 28.08, 28.10 | 32.91, 32.88 | x1.17 | yes, both repeats |

The RTX 4090 replies have the same hashes as the lance-v1 replies in `../rtx4090-limit32/decode.tsv`. That was a
separate run on the old base, so its tokens per second are not compared with these. Peak memory on the
RTX 4090 was 23,400 MiB in every run but one control run (23,779 MiB).

## Not run on this base

- Any other card. For RTX 30-series and newer, this base rests on the RTX 4090 alone; the RTX 5090 receipts
  are from the old base.
- Perplexity and KL divergence, the code benchmarks, the retrieval test.
- Generation without speculative decoding, and `scripts/hiperf` or any other switch.
- 128K and 193K prompt tokens; 249K on the Quadro RTX 8000 (its runs used a 131,072-token context).
- The Docker image.
