## HumanEval+ replies, q8_0 K/V (EvalPlus 0.3.1 codegen, greedy, 164 tasks; server argv as pod-5090: ctx 262144, MTP 2, -t 8 -tb 8)

| run | tasks | base pass | plus pass | sanitized file sha256 | server started | FA kernels launched |
|---|---:|---:|---:|---|---|---|
| q8-control-c1 | 164 | 152 | 146 | c31af6654ff91f5a | 2026-12-03T14:37:00Z | MMA K/V=f16 (converted or f16) ncols1={1,2,4,8}; vec K/V=q8_0 |
| q8-control-c2 | 164 | 152 | 146 | c31af6654ff91f5a | 2026-12-03T14:54:19Z | MMA K/V=f16 (converted or f16) ncols1={1,2,4,8}; vec K/V=q8_0 |
| q8-default | 164 | 152 | 146 | e89eee7d0693edc7 | 2026-12-03T14:43:51Z | MMA K/V=f16 (converted or f16) ncols1={1,2,4,8}; MMA K/V=q8_0 DIRECT ncols1={4s,8s}; vec K/V=q8_0 |
| yesterday:q8-control | 164 | 152 | 146 | c31af6654ff91f5a | 2026-12-03T06:43:22Z | MMA K/V=f16 (converted or f16) ncols1={1,2,4,8}; vec K/V=q8_0 |
| yesterday:q8-default | 164 | 152 | 146 | e89eee7d0693edc7 | 2026-12-03T06:49:48Z | MMA K/V=f16 (converted or f16) ncols1={1,2,4,8}; MMA K/V=q8_0 DIRECT ncols1={4s,8s}; vec K/V=q8_0 |
| yesterday:q8-warp | 164 | 152 | 146 | e89eee7d0693edc7 | 2026-12-03T06:56:13Z | MMA K/V=f16 (converted or f16) ncols1={1,2,4,8}; MMA K/V=q8_0 DIRECT ncols1={1s,2s,4s,8s} |

| pair | identical raw replies | identical sanitized | differing task ids (new prompt tokens of that task in the first run of the pair) |
|---|---:|---:|---|
| q8-control-c1 vs q8-control-c2 | 164/164 | 164/164 | none |
| q8-control-c1 vs q8-default | 162/164 | 162/164 | HumanEval/131 (108), HumanEval/155 (103) |
| q8-control-c1 vs yesterday:q8-control | 164/164 | 164/164 | none |
| q8-control-c1 vs yesterday:q8-default | 162/164 | 162/164 | HumanEval/131 (108), HumanEval/155 (103) |
| q8-control-c1 vs yesterday:q8-warp | 162/164 | 162/164 | HumanEval/131 (108), HumanEval/155 (103) |
| q8-control-c2 vs q8-default | 162/164 | 162/164 | HumanEval/131 (108), HumanEval/155 (103) |
| q8-control-c2 vs yesterday:q8-control | 164/164 | 164/164 | none |
| q8-control-c2 vs yesterday:q8-default | 162/164 | 162/164 | HumanEval/131 (108), HumanEval/155 (103) |
| q8-control-c2 vs yesterday:q8-warp | 162/164 | 162/164 | HumanEval/131 (108), HumanEval/155 (103) |
| q8-default vs yesterday:q8-control | 162/164 | 162/164 | HumanEval/131 (108), HumanEval/155 (103) |
| q8-default vs yesterday:q8-default | 164/164 | 164/164 | none |
| q8-default vs yesterday:q8-warp | 164/164 | 164/164 | none |
| yesterday:q8-control vs yesterday:q8-default | 162/164 | 162/164 | HumanEval/131 (108), HumanEval/155 (103) |
| yesterday:q8-control vs yesterday:q8-warp | 162/164 | 162/164 | HumanEval/131 (108), HumanEval/155 (103) |
| yesterday:q8-default vs yesterday:q8-warp | 164/164 | 164/164 | none |

- q8-control-c1: 164 prompt evaluations logged (tasks 164); new prompt tokens <= 64: 0, 65-128: 40, > 128: 124
- q8-control-c2: 164 prompt evaluations logged (tasks 164); new prompt tokens <= 64: 0, 65-128: 40, > 128: 124
- q8-default: 164 prompt evaluations logged (tasks 164); new prompt tokens <= 64: 0, 65-128: 40, > 128: 124
- yesterday:q8-control: 164 prompt evaluations logged (tasks 164); new prompt tokens <= 64: 0, 65-128: 40, > 128: 124
- yesterday:q8-default: 164 prompt evaluations logged (tasks 164); new prompt tokens <= 64: 0, 65-128: 40, > 128: 124
- yesterday:q8-warp: 164 prompt evaluations logged (tasks 164); new prompt tokens <= 64: 0, 65-128: 40, > 128: 124
