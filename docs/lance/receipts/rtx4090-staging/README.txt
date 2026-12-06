pod-ampere: RTX 4090 (sm89), driver 595.112.07, 2026-12-02. Everything here was produced by ../report.py and ../finalize.py
from ../harvest/w/out (rows.jsonl = one JSON object per timing run; bin/<sha256>.bin = raw f32 outputs; ref/*.f64 = double references).

timing.tsv        one row per shape (100). Per arm: median us for passes 1-4, min us, GPU temp before the run, kernel label.
                  Ratios are TIME ratios a/b per pass (below 1 = a faster). Verdict columns use passes 1 and 2; later passes are shown beside them.
memory.tsv        peak nvidia-smi memory.used (100 ms sampling) minus idle floor, at 250112 KV rows, per arm.
agreement.tsv     bit-identity (sha256 of the raw output) and NMSE between arms, NMSE vs the f64 reference at 1 query.
verdict.txt       the text summary: staging, head-to-head, kernels per arm, ratios vs control, memory, agreement.
correctness.txt   FLASH_ATTN_EXT pass counts per arm.
build-receipts.txt  commits, tree hashes, build rc, warning counts, sha256 of binaries, phase times.

Arms: ours_on (all switches default), ours_stg0 (GGML_CUDA_FA_MMA_KV_STAGING=0), ours_off (all four switches =0), ctl_ours (0df40737),
      theirs_on (PR 31802 head b2b08877), theirs_off (GGML_CUDA_FATTN_MMA_FUSED=0), ctl_theirs (merge base 06fa894b).
Passes: 1 and 2 = the five ours/theirs arms, interleaved per shape, 100 shapes each (22:45:14Z-23:03:30Z).
        3 = all seven arms interleaved, 100 shapes, stride shape order (23:14:35Z-23:27:31Z).
        4 = all seven arms, stride order, stopped by a time box after 78-79 shapes (23:27:35Z-23:37:58Z).
        The two control trees exist only in passes 3 and 4 (their builds finished late; the pod had a 10.2-core CPU quota).
