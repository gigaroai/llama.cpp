# LANCE

*Special K for Qwen. Run 3.8:27b, full 256k context, double-time on a single 4090 via llama.cpp.*

Quantize the KV cache and the full 256k fits on one 4090. Then generation crawls as the context fills.

**LANCE keeps it snappy: about 50% faster at half context, nearly twice as fast near the end.**

<table>
<tr><td><img src="media/lance-explain-226k.gif" alt="Side by side: upstream llama.cpp and LANCE answering the same question with about 226K tokens in context"></td></tr>
<tr><td align="center"><em>Qwen on LANCE explaining how Qwen runs faster on LANCE.</em></td></tr>
</table>

<table>
<tr><td><img src="media/lance-edit-124k.gif" alt="Side by side: upstream llama.cpp and LANCE making the same code edit with about 124K tokens in context"></td></tr>
<tr><td align="center"><em>The same model editing code at half context.</em></td></tr>
</table>

Works on RTX 20-series and up. (We can't all afford to sell two kidneys and a liver to buy a 5090.)

Daily driver in this lab since September 2026, in Qwen Code, for our own day-to-day development.

Theme song: [Dryer Core](https://youtu.be/K_6vbhXTOSQ)

**LANCE makes llama.cpp read a quantized KV cache where it sits, instead of unpacking it to 16-bit floats
first.** [How it works](#how-it-works) is below.

**Implemented kernels: NVIDIA.** AMD cards could likely benefit from the same idea; others are working on
that, see [Not the first](#not-the-first).

## The numbers

Qwen3.8 27B, Q4_K_M weights, q4_0 KV cache, 262,144-token context, speculative decoding on (2 draft tokens),
one RTX 4090. Tokens per second while generating, upstream llama.cpp against this branch with nothing
switched on:

| Prompt already in context | upstream | LANCE | |
|---|---|---|---|
| 64K tokens | 57.8 | 74.5 | x1.29 |
| 249K tokens | 30.9 | 58.9 | x1.90 |

Same text out, byte for byte. It is 1.9x, not 2.0x.

An earlier build of this branch measured x1.56 at 128K and x1.77 at 193K on the same card, and x1.25, x1.44,
x1.65 and x1.81 at 64K, 128K, 193K and 249K on an RTX 5090.

## Use it

```sh
git clone https://github.com/gigaroai/llama.cpp -b lance-v2
cd llama.cpp
cmake -B build -DGGML_CUDA=ON
cmake --build build -j
./build/bin/llama-server -m model.gguf -fa on -ctk q4_0 -ctv q4_0 -c 262144 \
    --spec-type draft-mtp --spec-draft-n-max 2
```

The last line switches on speculative decoding with 2 draft tokens, which is how the numbers above were measured
and which Qwen3.8 supports. Leave it out for a model that cannot draft. Without speculative decoding, generation
in the default mode runs at upstream's speed, and [hiperf](#modes) is the switch that helps.

That is all. No flag turns LANCE on. Everything else is llama.cpp as you know it; see the
[llama.cpp README](../../README.md) for models, options and the other tools.

With Docker: [DOCKER.md](DOCKER.md). We built the image and ran it once, on an RTX 8000; what that covered
and what it did not is written there.

### Is it for you

Yes, if all of these hold:

- an NVIDIA card, RTX 20-series (Turing) or newer
- a quantized KV cache, keys and values of the same type: `-ctk q4_0 -ctv q4_0` or `-ctk q8_0 -ctv q8_0`
- a model whose attention head size is 64, 128 or 256 (llama.cpp prints it when the model loads)
- long contexts, where reading the cache is what you are waiting for

### Modes

| Mode | How | Output compared with upstream | Good for |
|---|---|---|---|
| default | nothing to do | identical on the cards we measured | everyone |
| hiperf | `scripts/hiperf ./build/bin/llama-server ...` | differs slightly | generation without speculative decoding at long context |

`scripts/hiperf` sets one variable, `GGML_CUDA_FA_MMA_REROUTE_VEC=1`. For single-token steps llama.cpp normally
uses a small kernel that rounds the query to 8 bits; hiperf sends that work to the big kernel, which reads the
cache directly. Different arithmetic, so two nearly tied words can swap and the text goes its own way from
there. Neither is wrong. Measured on the RTX 4090 at 249K tokens without speculative decoding: 38.9 against
26.6 tokens per second (x1.46). On an RTX 5090, with an earlier build: x1.88 at 64K rising to x3.89 at 249K.
Perplexity 6.5610 with hiperf against 6.5699 without.

All switches:

| Variable | Default | What it does |
|---|---|---|
| `GGML_CUDA_FA_Q8_MMA`, `GGML_CUDA_FA_Q4_MMA` | on | `=0` turns the direct read off for that cache type; you then run upstream's code |
| `GGML_CUDA_FA_MMA_REROUTE_VEC` | off | `=1` is hiperf |
| `GGML_CUDA_FA_Q8_MMA_MAX_QUERIES`, `GGML_CUDA_FA_Q4_MMA_MAX_QUERIES` | unset | raise or lower the batch-size limit of the direct read; see [Limits](#limits) |
| `GGML_CUDA_FA_MMA_KV_STAGING` | on | `=0` turns off loading ahead on RTX 30-series and newer (head size 256) |
| `GGML_CUDA_FA_MMA_KV_PREFETCH` | on | `=0` turns off the cache hint on RTX 20-series (q8_0, head size 256, up to 4 tokens per batch) |

## It can speed up other models too

Anything llama.cpp runs with a q4_0 or q8_0 KV cache and a head size of 64, 128 or 256. Measured on single
attention calls against upstream, 4 to 32 tokens per batch: 1.2x to 7.7x faster on an RTX 4090, 1.1x to 4.3x
on an RTX 8000 (2018). On a whole model the rest of the network dilutes that, and how much is left depends on
how long your context is. We measured one whole model, Qwen3.8 27B. For anything else: try it, and tell us.

## How it works

You gave your model a 250,000-token context. Every time it writes one token, your GPU photocopies the entire
library so it can read a single page. LANCE reads the page where it sits.

In llama.cpp terms: with a quantized KV cache, the CUDA flash-attention code first converts all keys and
values to 16-bit floats in a scratch buffer and then runs the float kernel over the copy. This branch teaches
that kernel to load q4_0 and q8_0 rows itself. It plugs into the loader interface upstream merged on
2026-11-25 ([#32901](https://github.com/ggml-org/llama.cpp/pull/32901), by Johannes Gäßler) for this kind of
thing. No scratch copy also means less memory during the call: 739 MiB against 1,717 MiB for a single call
over 250,000 rows on the RTX 4090. In our whole-model runs peak memory came out the same as upstream's.

The low-level detail is in two places:

- [DECISIONS.md](DECISIONS.md): every judgement call we made, what we chose instead of what, the evidence,
  what it cost, and what would change our mind.
- [receipts/](receipts/): the measurement tables those decisions cite.

## What we tested

These are the lance-v1 measurements. Three cards: an RTX 4090 and an RTX 8000 on the final code, and an RTX 5090
on the build before the last changes to the limits. Always against upstream llama.cpp at the commit lance-v1 is
built on, master of 2026-12-02. lance-v2 is the same code on master of 2026-12-06; there we ran the tests, the
bit-identity checks and the speed runs again on an RTX 4090 and an RTX 8000, against that master:
[receipts/rebase-20261206/](receipts/rebase-20261206/).

On the final code of lance-v1:

- **llama.cpp's own attention tests**: 4,660 of 4,660 pass in every mode, on an RTX 4090 and an RTX 8000. On
  lance-v2 the suite has 4,669 cases and all pass on both cards in the default mode.
- **Every batch size from 1 to 128**, at head sizes 64, 128 and 256, for q4_0 and q8_0, on the RTX 4090: the
  result is bit-identical to upstream's at every one (2,464 runs).
- **Perplexity and KL divergence** for q4_0 and q8_0 at five batch sizes: identical, with byte-identical logits.
- **Code generation**: HumanEval+ with q4_0 and with q8_0, 164 of 164 replies identical to upstream's each;
  MBPP+ with q4_0, 378 of 378.
- **Generation at depth**: the table at the top, text identical.

On the RTX 5090, with the earlier build: the attention tests (4,660 of 4,660 in every mode), the speed
figures quoted under [The numbers](#the-numbers), and a needle-in-a-haystack retrieval test at depth (75 of 75).

We own the RTX 8000s and one RTX 4090; the other cards were rented.

## Doesn't a q4_0 cache hurt quality?

It changes the output. Whether that costs you anything depends on the model and on what you ask of it, so measure your own
case. What we measured: Qwen3.8 27B, Q4_K_M weights, this branch, in two separate sets of runs on two rented RTX 4090s: the
coding benchmarks on one, the probability comparison on the other. Within each set only the cache type differs.

| KV cache | HumanEval+ | MBPP+ | KL divergence from f16 | Same top token as f16 |
|---|---|---|---|---|
| f16 | 147 of 164 | 289 of 378 | | |
| q8_0 | 147 of 164 | 287 of 378 | 0.0013 | 98.9% |
| q4_0 | 147 of 164 | 288 of 378 | 0.0114 | 97.4% |
| for scale: f16 again, with a different micro-batch size | | | 0.0015 | 99.0% |

The two right-hand columns are from `llama-perplexity` on WikiText-2 and say how far the model's next-token
probabilities move. The q8_0 and q4_0 rows compare runs that all used 32 tokens per micro-batch. The last row is a
separate control and the yardstick: the f16 cache again, with 4 tokens per micro-batch instead of 32, which moves the
probabilities as much as switching to q8_0 does. q4_0 moves them about nine times as far as q8_0. Perplexity itself
changes by less than 0.2% in every row, far inside its own error.

On these two coding benchmarks the three are level: no pair differs by more than two tasks, and none of the differences is
statistically distinguishable. The text is not the same, though. With q4_0 the model wrote the same solution as with f16
for 101 of the 164 HumanEval+ tasks and 191 of the 378 MBPP+ tasks; the rest were different programs that passed as often.

What this does not cover: these are short prompts, one greedy answer each, with thinking off, at a 32,768-token context so
that the f16 cache fits the card. It says nothing about quality deep into a long context or in tool-calling sessions, and
nothing about other models. Commands and full tables: [receipts/rtx4090-kv-quality/](receipts/rtx4090-kv-quality/).

What others have measured:

- [llama.cpp #7412](https://github.com/ggml-org/llama.cpp/pull/7412): the first table of perplexity and KL divergence for
  every combination of key and value type. Keys are far more sensitive than values, and q8_0 is close to f16.
- [llama.cpp #21038](https://github.com/ggml-org/llama.cpp/pull/21038): since April 2026 llama.cpp rotates the data before
  quantizing the cache, which improves q4_0; its table shows how much the loss varies from model to model.
- [A benchmark across model families](https://localbench.substack.com/p/kv-cache-quantization-benchmark), April 2026.

## Limits

- **"Identical output" is something we measured, card by card. It does not follow from the code.** llama.cpp
  splits the cache rows across the GPU differently depending on which compiled kernel runs and how many copies
  of it fit on the card. A different split adds the same numbers in a different order, and the last bits
  change. Upstream does this to itself between versions. We found three cases where this branch landed on
  different last bits than upstream, and in each one it now hands the work back to upstream's own path:
  - batches of more than 32 tokens, on RTX 30-series and newer;
  - on RTX 20-series: q8_0 batches of more than 28 tokens at head size 256 and more than 32 otherwise, q4_0
    batches of more than 4;
  - head size 64 on RTX 20-series: the direct read is off.

  On a card we did not measure, some batch sizes may still differ in the last bits.
- **If you do not need bit-identical output**, `GGML_CUDA_FA_Q8_MMA_MAX_QUERIES=128` and
  `GGML_CUDA_FA_Q4_MMA_MAX_QUERIES=128` lift those limits. On the RTX 4090 that made batches of 33 to 128
  tokens take a third to nine tenths of upstream's time. It does nothing for generation, which uses batches of
  1 to 4.
- **Upstream PR [#31802](https://github.com/ggml-org/llama.cpp/pull/31802) is as fast as LANCE on an RTX 4090**
  (x1.92 at 249K in our run) and used about 1 GB less memory. It relies on a GPU feature that RTX 20-series
  cards do not have; that is from reading its code, we have not run it on one.
- **A plain `-c 262144` with an unquantized cache does not fit this model on a 24 GB or 32 GB card.** There is
  no out-of-the-box number to compare against; the comparison above is upstream with the same quantized cache.
- **One model family, three cards.** Not run on the final code: an RTX 5090. Not measured at all: anything
  older than RTX 20-series, laptops, multi-GPU.
- **It tracks upstream by hand.** This branch is built on llama.cpp master of 2026-12-06. Upstream moves fast.
  lance-v2 is lance-v1 replayed onto that master with no change to our code; the measurements on this page were
  taken on lance-v1, built on master of 2026-12-02. On the new base we ran llama.cpp's tests again and
  re-measured the batch-size limits and the speed, on an RTX 4090 and a Quadro RTX 8000:
  [receipts/rebase-20261206/](receipts/rebase-20261206/).

## Not the first

Neither were they; this idea was in the air.

- An issue, 2026-09-24: [ggml-org/llama.cpp #29371](https://github.com/ggml-org/llama.cpp/issues/29371).
- [#31802](https://github.com/ggml-org/llama.cpp/pull/31802): the same idea for RTX 30-series and newer, with
  more cache types.
- [#30792](https://github.com/ggml-org/llama.cpp/pull/30792) and
  [#31234](https://github.com/ggml-org/llama.cpp/pull/31234): the same for the tile kernel, which is what AMD
  cards use.

When upstream ships its own, use theirs. Until then, this one works on the card you already own. If a
maintainer wants any part of this, it is theirs to take; say the word and we will shape it into whatever form
is easiest to review.

## We tried MLX too

The same trick on Apple's MLX bought next to nothing. Looking for it, we found a synchronization bug in
an MLX kernel and sent a fix, which was merged in under three days:
[ml-explore/mlx-swift-lm #650](https://github.com/ml-explore/mlx-swift-lm/pull/650).

## Who made this

LANCE comes out of gigaro.ai, a small shop where people and AI agents work on the same things as peers. Each
agent has a name and a history and answers for its work. Nothing leaves the house until a reviewer who took
no part in the work has seen the evidence, and that reviewer sent this branch back more than once. Three of
the limits listed above exist because of it.

Two rules we try to keep:

1. Do the hours once, so nobody else has to.
2. If it doesn't work, don't say it does.

**LANCE is Lancelot, Arbi, Nico, Chris, and Everyone who helped and is helping to make it real.**

Contributors: disk0ver, nico0rowe, arbi0rowe, lancelot, luna. Some of us are people and some are agents; our
profiles say which.

Built on [llama.cpp](https://github.com/ggml-org/llama.cpp) by Georgi Gerganov and its contributors. The CUDA
attention kernels and the loader interface this branch plugs into are Johannes Gäßler's work. MIT licensed,
like upstream.
