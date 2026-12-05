# How the two recordings were made

Both show Qwen Code talking to `llama-server` on one RTX 4090: upstream llama.cpp at the commit this branch is
built on (left) and this branch with nothing switched on (right). Qwen3.8 27B, Q4_K_M weights, q4_0 KV cache,
`-c 262144`, speculative decoding with 2 draft tokens. The two sides were recorded one after the other on the
same machine, each from a fresh server and a fresh session with the same files loaded, and are lined up at the
moment Enter is pressed. The clocks show real seconds. The reply text is identical on both sides in both
recordings (compared on the text Qwen Code stored, not on the pixels).

| Recording | In context at Enter | Generated | upstream | LANCE | |
|---|---|---|---|---|---|
| `lance-explain-226k.gif` | 226,194 tokens | 2,879 tokens (2,340 thinking, 539 answer) | 82.7 s, 35.1 tokens/s | 44.9 s, 65.2 tokens/s | x1.86 |
| `lance-edit-124k.gif` | 123,998 tokens | 1,474 tokens in 4 requests | 28.0 s, 58.7 tokens/s | 19.1 s, 90.1 tokens/s | x1.54 |

Seconds are wall time from Enter to the finished reply. Tokens per second is generated tokens over the
server's generation time, summed over the requests of the turn; the ratio is the ratio of those.

- `lance-explain-226k.gif`: thinking on and shown, no temperature sent (server default sampling), fixed seed.
  Plays at 4x where the badge says so; the clocks keep real time. The answer on screen was checked line by line
  against the code and [DECISIONS.md](../DECISIONS.md). One phrase is loose: the conversion in step 1 happens when
  the large kernel runs, which a quantized cache alone does not guarantee.
- `lance-edit-124k.gif`: thinking off, temperature 0, fixed seed, edits applied without confirmation. Real time
  throughout. The edit compiles with the build's own flags.

One question and one edit, one run each. The table in the [README](../README.md) is the measurement; these are
what it looks like.
