## Retrieval (25 saved cases, 3 needles each; cases.jsonl sha256 c72900bf583ccb87fd83ab97ca9d2fa285c284ebc3d3bd102c5c720918369130)

| arm | cases | codes recovered | correct associations | prompt tokens min-max | truncated | launched FA kernels (direct K/V = q4_0/q8_0 type arguments) |
|---|---:|---:|---:|---|---|---|
| q4-control | 25/25 | 75/75 | 75/75 | 63919-164921 | 0 | MMA K/V=f16 (converted or f16) ncols1={1,2,4,8}; vec K/V=q4_0 |
| q4-default | 25/25 | 75/75 | 75/75 | 63919-164921 | 0 | MMA K/V=f16 (converted or f16) ncols1={1,2,4,8}; MMA K/V=q4_0 DIRECT ncols1={4,4s}; vec K/V=q4_0 |
| q4-warp | 25/25 | 75/75 | 75/75 | 63919-164921 | 0 | MMA K/V=f16 (converted or f16) ncols1={1,2,4,8}; MMA K/V=q4_0 DIRECT ncols1={2,4,4s} |
| q8-control | 25/25 | 75/75 | 75/75 | 63919-164921 | 0 | MMA K/V=f16 (converted or f16) ncols1={1,2,4,8}; vec K/V=q8_0 |
| q8-default | 25/25 | 75/75 | 75/75 | 63919-164921 | 0 | MMA K/V=f16 (converted or f16) ncols1={1,2,4,8}; MMA K/V=q8_0 DIRECT ncols1={4s,8s}; vec K/V=q8_0 |

- q4-default vs q4-control: 25/25 replies byte-identical; differing case indices: []
- q4-warp vs q4-control: 25/25 replies byte-identical; differing case indices: []
- q8-default vs q8-control: 25/25 replies byte-identical; differing case indices: []

## Code eval (EvalPlus 0.3.1, one greedy sample per task, max 768 new tokens, thinking off, top_k 1)

| arm | dataset | tasks generated | base pass | plus pass (base and plus) | network-isolated scoring | sanitized samples sha256 | launched FA kernels |
|---|---|---:|---:|---:|---|---|---|
| q4-control | humaneval | 164 | 151/164 | 145/164 (88.41%) | False | fd5a92b0a4affde9 | MMA K/V=f16 (converted or f16) ncols1={1,2,4,8}; vec K/V=q4_0 |
| q4-control | mbpp | 378 | 340/378 | 287/378 (75.93%) | False | 42d5bfa40bbf4f62 | MMA K/V=f16 (converted or f16) ncols1={1,2,4,8}; vec K/V=q4_0 |
| q4-default | humaneval | 164 | 151/164 | 145/164 (88.41%) | False | fd5a92b0a4affde9 | MMA K/V=f16 (converted or f16) ncols1={1,2,4,8}; MMA K/V=q4_0 DIRECT ncols1={4}; vec K/V=q4_0 |
| q4-default | mbpp | 378 | 340/378 | 287/378 (75.93%) | False | 42d5bfa40bbf4f62 | MMA K/V=f16 (converted or f16) ncols1={1,2,4,8}; MMA K/V=q4_0 DIRECT ncols1={4}; vec K/V=q4_0 |
| q4-warp | humaneval | 164 | 151/164 | 145/164 (88.41%) | False | fd5a92b0a4affde9 | MMA K/V=f16 (converted or f16) ncols1={1,2,4,8}; MMA K/V=q4_0 DIRECT ncols1={1,2,4} |
| q4-warp | mbpp | 378 | 340/378 | 287/378 (75.93%) | False | 42d5bfa40bbf4f62 | MMA K/V=f16 (converted or f16) ncols1={1,2,4,8}; MMA K/V=q4_0 DIRECT ncols1={1,2,4} |
| q8-control | humaneval | 164 | 152/164 | 146/164 (89.02%) | False | c31af6654ff91f5a | MMA K/V=f16 (converted or f16) ncols1={1,2,4,8}; vec K/V=q8_0 |
| q8-default | humaneval | 164 | 152/164 | 146/164 (89.02%) | False | e89eee7d0693edc7 | MMA K/V=f16 (converted or f16) ncols1={1,2,4,8}; MMA K/V=q8_0 DIRECT ncols1={4s,8s}; vec K/V=q8_0 |
| q8-warp | humaneval | 164 | 152/164 | 146/164 (89.02%) | False | e89eee7d0693edc7 | MMA K/V=f16 (converted or f16) ncols1={1,2,4,8}; MMA K/V=q8_0 DIRECT ncols1={1s,2s,4s,8s} |

| comparison | dataset | identical sanitized solutions | identical raw replies | differing task ids | control-only plus passes | other-only plus passes | exact McNemar p |
|---|---|---:|---:|---|---:|---:|---:|
| q4-default vs q4-control | humaneval | 164/164 | 164/164 | none | 0 | 0 | 1 |
| q4-warp vs q4-control | humaneval | 164/164 | 164/164 | none | 0 | 0 | 1 |
| q4-default vs q4-control | mbpp | 378/378 | 378/378 | none | 0 | 0 | 1 |
| q4-warp vs q4-control | mbpp | 378/378 | 378/378 | none | 0 | 0 | 1 |
| q8-default vs q8-control | humaneval | 162/164 | 162/164 | HumanEval/131, HumanEval/155 | 0 | 0 | 1 |
| q8-warp vs q8-control | humaneval | 162/164 | 162/164 | HumanEval/131, HumanEval/155 | 0 | 0 | 1 |
