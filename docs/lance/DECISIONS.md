# LANCE: decisions

Judgement calls made for the CUDA MMA flash-attention kernel that reads q8_0 / q4_0 K/V data directly ("LANCE").
One entry per call, numbered, newest last. Entries are not rewritten: a changed mind is a new entry that names the
one it replaces. Every entry has the same five lines.

Terms: "control" is upstream llama.cpp at the commit this branch is based on. "Default" is this branch with no
environment variable set. "Conversion" is what control does for quantized K/V in the MMA kernel: convert K and V
to FP16 in a scratch buffer, then run the FP16 kernel. Timings are of single flash-attention ops unless a model is
named. receipts: docs/lance/receipts/

## 1. The vec kernel is kept by default; replacing it with the MMA kernel is opt-in

- Decided: 2026-12-03. For the ops where upstream selects the vec kernel (1 query, 2 queries on some GPUs), this
  branch selects it too. `GGML_CUDA_FA_MMA_REROUTE_VEC=1` (or `scripts/lance-warp <command>`) sends those ops to
  the MMA kernel with the direct load instead.
- Instead of: rerouting by default, as the first version of this branch did and as ggml-org/llama.cpp PR 31802 does.
- Evidence: the reroute is the only switch here that changes results. RTX 4090, Qwen3.8 27B Q4_K_M, q4_0 K/V,
  WikiText-2, batch size 1: perplexity 6.5610 with the reroute against 6.5699 for control and for default, whose
  logits are byte-identical to each other (0 of 2044 rows differ); generated text with the reroute differs from
  control at 64K and at 249K prompt tokens. Speed without speculative decoding, same model and card: default
  x1.00 of control at 64K and at 249K prompt tokens, reroute x1.10 and x1.41. receipts: docs/lance/receipts/
- Cost: without speculative decoding the default gains nothing. At 1-2 queries PR 31802 is 1.34x-3.68x faster
  than the default (geometric mean 2.09x over 40 shapes, RTX 4090), and the default is 1.31x-3.81x slower than
  this branch's own reroute.
- Would change if: the project decides that a faster default is worth a change in results on Ada Lovelace and
  newer, or upstream itself moves these ops to the MMA kernel.

## 2. Staging of quantized K/V data with cp_async is kept, on by default

- Decided: 2026-12-03. From Ampere, with head size 256, the kernel copies the raw quantized bytes of the next row
  group into shared memory with cp_async while it works on the current one. `GGML_CUDA_FA_MMA_KV_STAGING=0`
  turns it off.
- Instead of: the synchronous load only, which is what the upstream loader interface offers and what is simpler.
- Evidence: RTX 4090, same binary on against off, 100 shapes (head size 256 and 128, q8_0 and q4_0, 1-64 queries,
  8192-250112 K/V rows): the staged kernel ran in 34 shapes; faster in 22 (q4_0 +4.7% to +14.7%; q8_0 with 16 and
  64 queries +3.2% to +6.7%), within noise in 12, slower in none by the rule "more than 2% in both passes".
  Results bit-identical on against off in 100 of 100 shapes; same peak memory. receipts: docs/lance/receipts/
- Cost: one shape is a steady 2% slower (q8_0, 32768 rows, 1 query). The kernels with staging use more shared
  memory (about 33 KB to 38-42 KB for the 8-column decode kernels). More code and one more code path.
- Would change if: a GPU or shape is found where staging is more than 2% slower in repeated passes, or upstream
  review asks for the minimal loader only (the staging is a separate commit and can be dropped alone).

## 3. The L2 prefetch for q8_0 on Turing is kept, on by default

- Decided: 2026-12-03. On Turing (compute capability 7.5), head size 256, up to 4 queries, the kernel hints the
  q8_0 blocks it loads next to L2. `GGML_CUDA_FA_MMA_KV_PREFETCH=0` turns it off.
- Instead of: no Turing-specific code (Turing has no cp_async, so the staging of entry 2 does not exist there).
- Evidence: RTX 8000, same binary, three on/off pairs, q8_0, head size 256, 8192-250112 K/V rows: faster in 13
  of 15 eligible shapes. 4 queries +6.3% (8192 rows) to +9.7% (131072-250112 rows); 2 queries +5.1% to +6.2% at
  every depth; 1 query +5.2%, +6.2%, +3.6%, +1.2% at 8192, 32768, 65536, 131072 rows. Results bit-identical
  on against off in all 25 shapes measured. receipts: docs/lance/receipts/
- Cost: 1 query at 250112 rows is 1.1% slower in all three pairs. Code that only one GPU generation uses.
- Would change if: the loss at 1 query and long context is confirmed to grow, or it is measured to hurt on
  another Turing card.

## 4. The q4_0 query limit from Ampere is raised to the q8_0 limit (128)

- Decided: 2026-12-03. From Ampere the kernel reads q4_0 K/V directly for up to 128 queries at every head size it
  is compiled for, the same limit as q8_0. Turing keeps 4. `GGML_CUDA_FA_Q4_MMA_MAX_QUERIES` overrides it.
- Instead of: the previous limits (4 queries; 64 with head size 128 from Ampere), which came from measurements
  of an older version of the kernel; or no limit at all; or raising Turing as well.
- Evidence: RTX 4090, head size 256, limit set to 128 through the override, time against the conversion it
  replaces: 0.38-0.68 with 16 queries (geometric mean 0.44), 0.91-0.93 with 64 queries from 32768 rows. Peak
  memory at 250112 rows and 16 queries 739 MiB against 1717 MiB. Results bit-identical to the conversion in all
  10 shapes that change. Time against PR 31802 at head size 256: from 2.52x to 1.10x with 16 queries and from
  1.22x to 1.15x with 64 queries (geometric means). receipts: docs/lance/receipts/
- Cost: one shape is 2% slower than the conversion (8192 rows, 64 queries). Not measured when decided: head size
  64 with more than 4 queries; head size 128 with 65-128 queries; anything on Turing with more than 4 queries,
  which is why Turing stays at 4 (its q8_0 limit is 32, not 128, so "the same as q8_0" has no measured meaning
  there).
- Would change if: a shape of 5-128 queries is measured to be more than 5% slower than the conversion on an
  Ampere or newer card; or q4_0 is measured on Turing with more than 4 queries (then Turing gets its own number).

## 5. "Identical output" is claimed for the default mode only

- Decided: 2026-12-03. The claim "output identical to upstream" is dropped for the reroute mode of entry 1 and
  kept for the default mode, with the exception named under Cost.
- Instead of: the unqualified claim "identical with the switches on or off" made for an earlier version; or no
  identity claim at all.
- Evidence: default against control, same card and model (Qwen3.8 27B Q4_K_M). RTX 4090, q4_0 K/V: generated
  text byte-identical at 64K, 128K, 193K and 249K prompt tokens (two requests each); perplexity logits
  byte-identical at batch sizes 1 and 4. RTX 5090: 773 of 775 compared items identical (decode replies, printed
  perplexity and KL-divergence figures for q4_0 and q8_0, 25 of 25 retrieval replies for each type, 164 of 164
  HumanEval+ and 378 of 378 MBPP+ replies for q4_0). Single ops: default bit-identical to control in 100 of 100
  shapes on an RTX 4090. With the reroute: see entry 1. receipts: docs/lance/receipts/
- Cost: a weaker headline. And one open exception when this was written: with q8_0 K/V, 2 of 164 HumanEval+
  replies differed between default and control on the RTX 5090 (same scores); both had a prompt batch of at most
  128 tokens, where default reads q8_0 directly and control converts; control had not been run twice, and the
  single-op identity checks had covered q8_0 only up to 64 queries.
- Would change if: the q8_0 exception is traced to the direct load (then the claim is narrowed or the q8_0 limit
  lowered, as a new entry); or any default-mode difference from control is found that control does not also
  show against itself.

## 6. With head size 256 the direct load stops at 56 queries (q8_0) and 64 queries (q4_0)

- Decided: 2026-12-03. From Ampere the built-in limits with head size 256 are 56 queries for q8_0 and 64 for
  q4_0. Head sizes 64 and 128 keep 128. Turing is unchanged (32 and 4). This replaces the head-size-256 part of
  entry 4, and the q8_0 limit of 128 that predates these records. The environment overrides still work.
- Instead of: 128 for both (entry 4); or 80 for both, the largest limit under which every result is bit-identical
  to control on the card measured.
- Evidence: RTX 5090, head size 256 (4 K/V heads, 6 query heads per K/V head), default against control. Every
  query count from 1 to 128 at 8192 rows: results differ at 81-88, 97-104 and 113-120 queries, the counts where
  the kernel's general stream-k fixup runs, and are bit-identical at all other counts; head sizes 64 and 128 are
  bit-identical at every count. Time default / control at 8192, 32768 and 131072 rows, two passes: q8_0 0.88 /
  0.50 / 0.45 with 16 queries, 1.02 / 0.88 / 0.87 with 56, 1.11 / 0.93 / 0.91 with 64, 1.18 / 1.07 / 1.06 with
  128; q4_0 0.65 / 0.50 / 0.48 with 16, 0.95 / 0.94 / 0.95 with 64, 0.99 / 0.99 / 1.00 with 80, 1.11 / 1.09 /
  1.12 with 128. Head size 128 with 128 queries: 0.92. In the differing shapes the direct result is bit-identical
  to the result of this kernel's previous implementation and of upstream 785322d1 (2026-11) in 15 of 15 shapes;
  it is control at 0df40737 whose conversion result changed there, and whose time halved (131072 rows, 100
  queries: 4722 us to 2450 us; direct 2652 us both times). Error against a double-precision reference is equal
  within 1.1% for both. receipts: docs/lance/receipts/
- Cost: between the new limits and 80 queries the direct load would still save the FP16 scratch memory and, from
  32768 rows, some time; that is given up. q4_0 stops at 64 and not 80 because the differing counts follow from
  the block count of the card and 81 was measured on one card only; 64 was also measured bit-identical on an RTX
  4090. Which upstream change altered the conversion result was not looked up. Not measured: these limits on an
  RTX 4090 or an Ampere card above 64 queries; head size 256 with a K/V head layout other than 4 x 6.
- Would change if: a query count up to the limit is measured to differ from control or to be more than 3% slower
  on an Ampere or newer card (lower it); or the general-fixup difference to control is explained and removed
  (then the limit is set by time alone).

## 7. The identity claim names its reference: control of the same commit, up to the limits of entry 6

- Decided: 2026-12-03. "Output identical to upstream" is claimed for default mode against control at the base
  commit of this branch, within the limits of entry 6. This closes the open exception of entry 5.
- Instead of: keeping limits of 128 and stating the exception; or dropping the claim.
- Evidence: the exception of entry 5 was the direct load. Control run twice on the RTX 5090 gave 164 of 164
  identical HumanEval+ replies with q8_0 K/V (and identical to a run on another host and driver); default differed
  from control in the same 2 tasks on both days, whose first prompt batches were 104 and 99 queries, inside the
  97-104 window of entry 6. Scores were equal (152 base, 146 plus). With the limits of entry 6 those batches use
  the conversion. receipts: docs/lance/receipts/
- Cost: not re-run with the limits of entry 6 built in: HumanEval+ and MBPP+. The claim rests on the per-count
  single-op comparison of entry 6 and on `GGML_CUDA_FA_Q8_MMA_MAX_QUERIES=64` removing the single-op difference.
- Would change if: any default-mode difference from control is found within the limits of entry 6.

## 8. The wrapper script is named `scripts/hiperf`

- Decided: 2026-12-03. `scripts/lance-warp` of entry 1 is renamed to `scripts/hiperf`. It does what it did
  before: it sets `GGML_CUDA_FA_MMA_REROUTE_VEC=1` for the command it runs.
- Instead of: keeping the name `scripts/lance-warp`.
- Evidence: none needed; only the name changed, the content of the script is the same.
- Cost: entry 1 names a script that no longer exists under that name.
- Would change if: the switch that the script sets is renamed or removed.

## 9. On Turing the direct q8_0 load with head size 256 stops at 28 queries

- Decided: 2026-12-03. On Turing the built-in q8_0 limit with head size 256 is 28 queries. Other head sizes keep
  32, q4_0 keeps 4, the limits from Ampere (entry 6) are unchanged. `GGML_CUDA_FA_Q8_MMA_MAX_QUERIES` still
  overrides it. The rule is the one of entry 6: the largest measured count up to which every measured count is
  bit-identical to control and not more than 3% slower at any row count.
- Instead of: 32 for all head sizes, which predates these records; or 31, the largest count that keeps 32 out.
- Evidence: RTX 8000, head size 256 (4 K/V heads, 6 query heads per K/V head), q8_0, direct load against
  control, two passes. Time direct / control at 8192, 32768 and 131072 rows: 0.88 / 0.89 / 0.89 with 16 queries,
  0.78 / 0.78 / 0.78 with 20, 0.93 / 0.91 / 0.91 with 24, 0.83 / 0.83 / 0.83 with 28, 1.07 / 1.09 / 1.10 with 32
  (1.06 to 1.10 in each single pass). Head size 128 (8 K/V heads, 4 query heads each): 0.69 / 0.67 / 0.66 with
  24 queries, 0.73 / 0.75 / 0.75 with 32. Results bit-identical to control in all 21 shapes.
  receipts: docs/lance/receipts/turing-limit/
- Cost: with 29, 30 and 31 queries the direct load is given up without having been measured. The ratio does not
  fall evenly with the count (24 is closer to control than 20 and 28), so the counts between the measured ones
  may be better or worse than their neighbours. Not measured: head size 64; any count other than 16, 20, 24, 28
  and 32; head size 128 other than 24 and 32 queries; another Turing card; a K/V head layout other than the two
  named; q4_0 on Turing above 4 queries (entry 4).
- Would change if: 29, 30 or 31 queries are measured within the rule (raise it); a count up to 28 is measured to
  differ from control or to be more than 3% slower on a Turing card (lower it); or head size 64 or 128 is
  measured more than 3% slower up to 32 queries (then they get their own number).

## 10. Addition to entry 9: 29 to 31 queries were measured too

- Decided: 2026-12-03. The Turing limit of 28 queries for q8_0 with head size 256 (entry 9) stands; the counts
  entry 9 lists as not measured between 28 and 32 have since been measured.
- Instead of: leaving entry 9's "not measured" line as the last word.
- Evidence: RTX 8000, head size 256, q8_0, direct load forced with `GGML_CUDA_FA_Q8_MMA_MAX_QUERIES=32` against
  control, two passes: time direct / control 1.066, 1.069, 1.071 with 29, 30, 31 queries at 8192 rows and 1.105,
  1.101, 1.100 at 131072 rows; results bit-identical. So 28 is the last count that is not slower at those row
  counts. The table is not in docs/lance/receipts/.
- Cost: none.
- Would change if: as entry 9.

## 11. On Turing the direct load is off for head size 64

- Decided: 2026-12-03. On Turing the built-in limits with head size 64 are 0 queries for q8_0 and for q4_0: the
  conversion is used, as in control. Head sizes 128 and 256 on Turing and all limits from Ampere are unchanged.
  The environment overrides still switch the direct load on. This is the "Would change if" of entry 7.
- Instead of: keeping 32 (q8_0) and 4 (q4_0) and stating the difference; or limits that keep only the counts
  measured identical (3 and 4 queries), which a single maximum cannot express.
- Evidence: RTX 8000, head size 64, default against control, the first time head size 64 was run on Turing.
  q8_0 differs from control at 2 and at 5-32 queries and is bit-identical at 1, 3, 4 and 33; q4_0 differs at 2
  only (every count 1-33 at 8192 rows; 2, 16, 28, 29, 32 also at 131072 rows, two passes, same hashes). With
  `GGML_CUDA_FA_Q8_MMA=0 GGML_CUDA_FA_Q4_MMA=0` the result equals control in 10 of 10 shapes, so it is the
  direct load. It is not the general stream-k fixup of entry 6: it occurs with the uniform fixup, and 33 queries
  with the general fixup are identical. Error against a double-precision reference, control / direct: 4.73e-07 /
  3.52e-07 with 2 queries, 1.05e-06 / 1.47e-06 with 16, 1.84e-06 / 2.68e-06 with 32 (q8_0, 8192 rows). Head
  sizes 128 and 256 on the same card: bit-identical in 64 of 64 shapes. On an RTX 5090 head size 64 was
  bit-identical at every count from 1 to 128. receipts: docs/lance/receipts/
- Cost: on Turing with head size 64 the direct load was 1.9x to 4.9x faster than the conversion in the shapes
  measured (time 0.20-0.55 of control); that is given up until the cause is known. The cause was not determined
  when this was decided; whether the difference predates the rebase onto 0df40737 was not checked.
- Would change if: the cause is found and removed, or shown to be a change in control's result as in entry 6
  (then the limits for head size 64 on Turing are set by entry 6's rule).

## 12. Cause of entry 11: the stream-k grid is sized per compiled kernel instance

- Decided: 2026-12-03. Entry 11 stands (direct load off for head size 64 on Turing). Bit-identity to control
  is claimed only where it was measured, card by card; it is not claimed to follow from the code.
- Instead of: lifting entry 11 because the cause is known; or sizing the direct instance's grid from the FP16
  instance, which changes the launcher and was not tried.
- Evidence: the launcher asks CUDA how many blocks of the specific kernel instance fit on one SM and sizes the
  stream-k grid from the answer. On the RTX 8000 (72 SMs) with head size 64, control's FP16 instance and the
  direct instance have the same tile, block size and shared memory but get 2 or 3 blocks per SM: a grid of 144
  against 216 with 2 queries, 216 against 144 with 5-32 queries (q8_0), 216 for both with 3 and 4 queries. A
  different grid splits the K/V rows differently, so partial sums are combined in another order. In 24 of 24
  probed shapes (head sizes 64, 128, 256) the results are bit-identical if and only if the grids are equal. The
  prefetch and the reroute play no part (32 of 32 shapes unchanged with `GGML_CUDA_FA_MMA_KV_PREFETCH=0`). The
  tile configuration is the same for both instances. Upstream alone shows the same effect: at 2 queries the
  conversion at 0df40737 differs from the conversion at 785322d1, and on 785322d1 the conversion of the previous
  implementation of this kernel differed from that of plain upstream at 8, 16 and 32 queries. receipts:
  docs/lance/receipts/
- Cost: identity to control depends on the card (SM count, and what fits on an SM) as well as on the shape, so
  it has to be measured per card; cards not measured may differ at rounding level in shapes not listed here. Not
  done: a run with the block count pinned to prove that equal grids give equal bits in the differing shapes;
  reading the register counts of the two instances. This does not explain entry 6: there both arms logged equal
  grids.
- Would change if: the grid of the direct instance is made equal to the FP16 instance's (then entry 11 can be
  lifted where that is measured identical); or upstream makes the grid independent of the instance.

## 13. From Ampere the direct load stops at 32 queries, for every head size

- Decided: 2026-12-03. From Ampere the built-in limits are 32 queries for q8_0 and for q4_0 at head sizes 64,
  128 and 256. This replaces the limits of entries 4 and 6 (56, 64 and 128). Turing is unchanged (entries 9 and
  11). The environment overrides still raise the limits.
- Instead of: keeping the limits of entry 6, which were derived on an RTX 5090 alone; or a limit per card model;
  or deciding at run time from whether the general stream-k fixup will run, which the selection code cannot see
  today and which was not tried.
- Evidence: RTX 4090, the code as built at 3f5ba07da and at 459c0d3e8, default against control, every query
  count from 1 to 128 at 8192 rows: not bit-identical at 33-48 queries for head size 256 (q8_0 and q4_0, inside
  the limits of 56 and 64), and at 33-48 and 65-112 for head sizes 128 and 64; bit-identical at every count
  from 1 to 32 for all three head sizes and both types. The differing counts are those where control runs the
  general stream-k fixup on this card; on the RTX 5090 that happened at 81-88, 97-104 and 113-120 with head size
  256 and at no count with head sizes 128 and 64. 32 is the largest limit under which every count is
  bit-identical on both cards. The difference is at rounding level (error against a double-precision reference
  equal within about 2%), but it reaches a model: perplexity of Qwen3.8 27B Q4_K_M at batch size 40 is 6.5721
  against 6.5750 for control with q4_0 K/V and 6.5595 against 6.5677 with q8_0; at batch sizes 1 and 64 the
  logits are byte-identical. Generation with speculative decoding is not affected by the limit (1-4 queries):
  x1.29 at 64K and x1.95 at 249K prompt tokens on this card, text identical to control. receipts:
  docs/lance/receipts/
- Cost: between 33 queries and the old limits the direct load took 0.33-0.93 of the conversion's time on the
  RTX 4090 and saved the FP16 scratch memory; that is given up by default. The limit is a statement about two
  cards: the counts at which the general fixup runs follow from the number of SMs, so a card with fewer SMs than
  an RTX 4090 may have such a count at or below 32. Not measured: any other Ampere or newer card; the new limit
  as built (it was derived from sweeps of builds with higher limits).
- Would change if: a count up to 32 is measured to differ from control on an Ampere or newer card; or the
  direct load can be made to follow the conversion wherever the general fixup runs (then the limit is set by
  time alone, as entry 6 intended).

## 14. The limits of entries 9, 11 and 13 were measured as built

- Decided: 2026-12-03. The limits stand as they are in 106b7f3a9: from Ampere 32 queries; on Turing 28 (q8_0,
  head size 256), 32 (q8_0, head size 128), 4 (q4_0), none with head size 64. The identity claim of entry 7 is
  made for the RTX 4090 and the RTX 8000 with this code, and by inference for the RTX 5090.
- Instead of: claiming identity from the sweeps of earlier builds with higher limits, which is how entries 6
  and 13 were derived.
- Evidence: the code as built, no environment variable set, against control. RTX 4090: every query count 1-128
  at 8192 rows for head sizes 256, 128 and 64 and every count 1-40 at 32768 and 131072 rows for head sizes 256
  and 128, q8_0 and q4_0: bit-identical at every count (2,464 runs); no count up to 32 slower than control in
  two passes (0.13-0.84 of its time at 4-32 queries). Qwen3.8 27B Q4_K_M: perplexity and KL divergence for q4_0
  and q8_0 at batch sizes 1, 16, 32, 40 and 64 with byte-identical logits; HumanEval+ 164 of 164 replies
  identical for q4_0 and for q8_0, MBPP+ 378 of 378 for q4_0; generation with speculative decoding x1.29 at 64K
  and x1.90 at 249K prompt tokens, text identical; without speculation x1.00, and x1.46 with scripts/hiperf at
  249K (text differs). RTX 8000: 96 of 96 shapes bit-identical. FLASH_ATTN_EXT passes in control and every
  switch arm on both cards. receipts: docs/lance/receipts/
- Cost: none.
- Would change if: as entries 9, 11 and 13. Not run with this code: an RTX 5090 (identical at 1-80 queries with
  head size 256 and at every count with head sizes 128 and 64 on an earlier build); q8_0 with a 262144 context
  on 24 GB (does not fit; q8_0 model runs used 131072).
