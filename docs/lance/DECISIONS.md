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
