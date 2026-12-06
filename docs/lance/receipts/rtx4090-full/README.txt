pod-full: one RTX 4090 (rented, driver 595.112.07, CUDA 12.8.93), 2026-12-03 00:11:57Z-02:37:27Z. Tables are produced by
../report_p1.py and ../report_p2.py from ../harvest/w/out (rows.jsonl = one JSON object per timing run; bin/<sha256>.bin = raw f32 outputs;
ref/*.f64 = double references; p2/, p2-nospec/, q/ = phase 2). On-pod scripts: ../kit/ (pod_full.py, driver2.sh, p2_model.py, p2_quality.py, ...).

Trees   CONTROL ggml-org/llama.cpp 0df40737cdbfc607aab2f21a5b75eec6d36be656
        OURS    control + 10 patches (git format-patch upstream-20261202..bab5e4fac, mail headers stripped, git apply --index);
                tree 08ee70b213ce316375082527e78385f623284813 verified on the pod == git rev-parse bab5e4fac^{tree}. No compile fix was needed:
                the three commits that had never been compiled for CUDA built (test-backend-ops target: 0 warning lines, 0 error lines;
                llama-server/llama-perplexity target: 1 CMake warning from scripts/ui-assets.cmake, the same in all three trees).
        THEIRS  PR 31802 head b2b088774f350fab0d94fefed9c7053e10dbeb40 (as expected)
        flags   -DGGML_CUDA=ON -DCMAKE_CUDA_ARCHITECTURES=native -DLLAMA_CURL=OFF -DLLAMA_OPENSSL=OFF -DLLAMA_USE_PREBUILT_UI=OFF -DCMAKE_BUILD_TYPE=Release

Phase 1
timing.tsv        one row per shape (100). Per arm: median us for passes 1 and 2, min us, GPU temperature before the run, kernel label; ratio columns.
                  Arms: ours_def (all defaults), ours_rr (REROUTE_VEC=1), ours_q4r_rr (Q4_MMA_MAX_QUERIES=128 + REROUTE_VEC=1),
                  ours_off (Q8_MMA=0 Q4_MMA=0 KV_STAGING=0 KV_PREFETCH=0), ctl, theirs_on. Interleaved per shape, arm order rotated, 2 passes.
verdict.txt       C1, C2, C3, ratio geomeans, kernels per arm, memory, agreement (text).
memory.tsv        peak nvidia-smi memory.used (100 ms sampling) minus idle floor at 250112 KV rows, per arm and pass.
agreement.tsv     bit-identity (sha256 of raw output) and NMSE between arms; NMSE vs the f64 reference at 1 query.
correctness.txt   FLASH_ATTN_EXT pass counts, 7 switch arms of OURS (all 4660/4660, no FAIL line).
build-receipts.txt  commits, tree hashes, build rc, warning counts, sha256 of binaries, phase times.

Phase 2 (Qwen3.8 27B Q4_K_M, sha256 f5f1dd89..., KV q4_0/q4_0, ctx 262144, flash attention on, all layers on GPU, MTP draft n-max 2)
model-table.tsv, model-summary.txt     depth x arm: generation t/s (two requests), speed-up over CONTROL, prefill t/s, VRAM, hashes, command lines.
                  Arms: control, ours_def, ours_rr (REROUTE_VEC=1), ours_rr_q4r (REROUTE_VEC=1 + Q4_MMA_MAX_QUERIES=128), theirs.
model-table-nospec.tsv, model-summary-nospec.txt   ADD-ON, not asked for: same flags without --spec-type/--spec-draft-n-max, depths 64K and 249K,
                  arms control, ours_def, ours_rr, theirs. Run because with MTP the reroute changed neither speed nor output.
quality.tsv       llama-perplexity (WikiText-2 test, -c 1024, 4 chunks, -b = -ub = 1 and 4) PPL per run with the kernels launched, and KLD pairs
                  (quality-runs.json, quality-kld.json = raw).
kernels-full.json   kernel entry points per process (launch logger), full template arguments.
sysinfo.txt, sysinfo-end.txt, gpu-final.txt, inputs.json

Limits: see the end of SUMMARY.txt.
