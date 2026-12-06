ggml_type 1 = F16, 2 = Q4_0, 8 = Q8_0. 'MMA K/V=q4_0 DIRECT' = the MMA kernel instance that reads quantized K/V itself (only in OURS); 'MMA K/V=f16' = MMA kernel on f16 K/V (the draft head's f16 cache, or quantized K/V converted first); ncols1 = queries per tile, suffix s = cp_async staging variant.

| process | arm | flash-attention kernels launched |
|---|---|---|
| klog-q4_0-mtp3-ctx196608/control-r1 | control | MMA K/V=f16 (converted or f16) ncols1={1,2,4,8}; vec K/V=q4_0 |
| klog-q4_0-mtp3-ctx196608/default-r1 | default | MMA K/V=f16 (converted or f16) ncols1={1,2,4,8}; MMA K/V=q4_0 DIRECT ncols1={4,4s}; vec K/V=q4_0 |
| klog-q4_0-mtp3-ctx196608/warp-r1 | warp | MMA K/V=f16 (converted or f16) ncols1={1,2,4,8}; MMA K/V=q4_0 DIRECT ncols1={2,2s,4,4s} |
| retrieval/q4-control | control | MMA K/V=f16 (converted or f16) ncols1={1,2,4,8}; vec K/V=q4_0 |
| retrieval/q4-default | default | MMA K/V=f16 (converted or f16) ncols1={1,2,4,8}; MMA K/V=q4_0 DIRECT ncols1={4,4s}; vec K/V=q4_0 |
| retrieval/q4-warp | warp | MMA K/V=f16 (converted or f16) ncols1={1,2,4,8}; MMA K/V=q4_0 DIRECT ncols1={2,4,4s} |
| retrieval/q8-control | control | MMA K/V=f16 (converted or f16) ncols1={1,2,4,8}; vec K/V=q8_0 |
| retrieval/q8-default | default | MMA K/V=f16 (converted or f16) ncols1={1,2,4,8}; MMA K/V=q8_0 DIRECT ncols1={4s,8s}; vec K/V=q8_0 |
| coding/q4-control/humaneval | control | MMA K/V=f16 (converted or f16) ncols1={1,2,4,8}; vec K/V=q4_0 |
| coding/q4-control/mbpp | control | MMA K/V=f16 (converted or f16) ncols1={1,2,4,8}; vec K/V=q4_0 |
| coding/q4-default/humaneval | default | MMA K/V=f16 (converted or f16) ncols1={1,2,4,8}; MMA K/V=q4_0 DIRECT ncols1={4}; vec K/V=q4_0 |
| coding/q4-default/mbpp | default | MMA K/V=f16 (converted or f16) ncols1={1,2,4,8}; MMA K/V=q4_0 DIRECT ncols1={4}; vec K/V=q4_0 |
| coding/q4-warp/humaneval | warp | MMA K/V=f16 (converted or f16) ncols1={1,2,4,8}; MMA K/V=q4_0 DIRECT ncols1={1,2,4} |
| coding/q4-warp/mbpp | warp | MMA K/V=f16 (converted or f16) ncols1={1,2,4,8}; MMA K/V=q4_0 DIRECT ncols1={1,2,4} |
| coding/q8-control/humaneval | control | MMA K/V=f16 (converted or f16) ncols1={1,2,4,8}; vec K/V=q8_0 |
| coding/q8-default/humaneval | default | MMA K/V=f16 (converted or f16) ncols1={1,2,4,8}; MMA K/V=q8_0 DIRECT ncols1={4s,8s}; vec K/V=q8_0 |
| coding/q8-warp/humaneval | warp | MMA K/V=f16 (converted or f16) ncols1={1,2,4,8}; MMA K/V=q8_0 DIRECT ncols1={1s,2s,4s,8s} |
| kld/f16-control-vs-f16 | control | logger v1 (FA launches not captured) |
| kld/f16-control | control | logger v1 (FA launches not captured) |
| kld/q4-control-ub2-vs-f16 | control | vec K/V=q4_0 |
| kld/q4-control-vs-f16 | control | MMA K/V=f16 (converted or f16) ncols1={4}; vec K/V=q4_0 |
| kld/q4-control-vs-q4control | control | MMA K/V=f16 (converted or f16) ncols1={4}; vec K/V=q4_0 |
| kld/q4-control | control | MMA K/V=f16 (converted or f16) ncols1={4}; vec K/V=q4_0 |
| kld/q4-default-vs-f16 | default | MMA K/V=q4_0 DIRECT ncols1={4}; vec K/V=q4_0 |
| kld/q4-default-vs-q4control | default | MMA K/V=q4_0 DIRECT ncols1={4}; vec K/V=q4_0 |
| kld/q4-warp-ub2-vs-f16 | warp | MMA K/V=q4_0 DIRECT ncols1={2} |
| kld/q4-warp-vs-f16 | warp | MMA K/V=q4_0 DIRECT ncols1={2,4} |
| kld/q8-control-ub2-vs-f16 | control | vec K/V=q8_0 |
| kld/q8-control-vs-f16-b | control | MMA K/V=f16 (converted or f16) ncols1={8}; vec K/V=q8_0 |
| kld/q8-control-vs-f16 | control | logger v1 (FA launches not captured) |
| kld/q8-control-vs-q8control | control | MMA K/V=f16 (converted or f16) ncols1={8}; vec K/V=q8_0 |
| kld/q8-control | control | MMA K/V=f16 (converted or f16) ncols1={8}; vec K/V=q8_0 |
| kld/q8-default-vs-f16-b | default | MMA K/V=q8_0 DIRECT ncols1={8s}; vec K/V=q8_0 |
| kld/q8-default-vs-f16 | default | logger v1 (FA launches not captured) |
| kld/q8-default-vs-q8control | default | MMA K/V=q8_0 DIRECT ncols1={8s}; vec K/V=q8_0 |
| kld/q8-warp-ub2-vs-f16 | warp | MMA K/V=q8_0 DIRECT ncols1={2s} |
| kld/q8-warp-vs-f16 | warp | MMA K/V=q8_0 DIRECT ncols1={2s,8s} |
