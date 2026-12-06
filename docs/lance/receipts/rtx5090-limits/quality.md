## Perplexity / KL divergence (llama-perplexity, WikiText-2 test, -c 1024, 4 chunks, -b = -ub = B, threads = CPU quota)

| run | arm | K/V | B | reference | rc | figures | FA kernels launched | stats text sha | logits file sha256 (reference-writing runs) |
|---|---|---|---:|---|---:|---|---|---|---|
| f16-control-b1 | control | f16 | 1 | (writes it) | 0 | Final estimate: PPL = 6.5615 +/- 0.35643 | MMA K/V=f16 (converted or f16) ncols1={1} | 7d57552150a59e40 | 90ce90b31c080a24 |
| f16-control-b4 | control | f16 | 4 | (writes it) | 0 | Final estimate: PPL = 6.5604 +/- 0.35631 | MMA K/V=f16 (converted or f16) ncols1={2,4} | 24fb063af4463324 | c16a6fba6919c889 |
| f16-control-b64 | control | f16 | 64 | (writes it) | 0 | Final estimate: PPL = 6.5690 +/- 0.35698 | MMA K/V=f16 (converted or f16) ncols1={2,8} | d21bc212f29a7167 | 62cbfb2877178714 |
| q4-control-b1-vs-f16 | control | q4_0 | 1 | f16-control-b1 | 0 | chunk PPL ln(PPL(Q)/PPL(base)) KL Divergence Δp RMS Same top p; Mean PPL(Q) : 6.569868 ± 0.357082; Mean PPL(Q)/PPL(base) : 1.001281 ± 0.001739; Mean PPL(Q)-PPL(base) : 0.008408 ± 0.011422; Maximum KLD: 0.155229; Same top p: 97.603 ± 0.338 % | vec K/V=q4_0 | c3e453ccd39badaf |  |
| q4-control-b1 | control | q4_0 | 1 | (writes it) | 0 | Final estimate: PPL = 6.5699 +/- 0.35708 | vec K/V=q4_0 | 5f2e7df0cc6ae4a1 | 655f8548f82e8d32 |
| q4-control-b4-vs-f16 | control | q4_0 | 4 | f16-control-b4 | 0 | chunk PPL ln(PPL(Q)/PPL(base)) KL Divergence Δp RMS Same top p; Mean PPL(Q) : 6.567870 ± 0.357019; Mean PPL(Q)/PPL(base) : 1.001136 ± 0.001521; Mean PPL(Q)-PPL(base) : 0.007455 ± 0.009993; Maximum KLD: 0.037952; Same top p: 98.386 ± 0.279 % | MMA K/V=f16 (converted or f16) ncols1={4}; vec K/V=q4_0 | ac475ab03391b04f |  |
| q4-control-b4 | control | q4_0 | 4 | (writes it) | 0 | Final estimate: PPL = 6.5679 +/- 0.35702 | MMA K/V=f16 (converted or f16) ncols1={4}; vec K/V=q4_0 | 79e44e36034a70f1 | 47127b2a09c17ae9 |
| q4-control-b64-vs-f16 | control | q4_0 | 64 | f16-control-b64 | 0 | chunk PPL ln(PPL(Q)/PPL(base)) KL Divergence Δp RMS Same top p; Mean PPL(Q) : 6.580873 ± 0.357601; Mean PPL(Q)/PPL(base) : 1.001812 ± 0.001653; Mean PPL(Q)-PPL(base) : 0.011904 ± 0.010869; Maximum KLD: 0.065082; Same top p: 97.798 ± 0.325 % | MMA K/V=f16 (converted or f16) ncols1={8}; vec K/V=q4_0 | 12b29dad9c55ec7e |  |
| q4-control-b64 | control | q4_0 | 64 | (writes it) | 0 | Final estimate: PPL = 6.5809 +/- 0.35760 | MMA K/V=f16 (converted or f16) ncols1={8}; vec K/V=q4_0 | bf871d6335892306 | f49faf691a6c07f9 |
| q4-default-b1-vs-f16 | default | q4_0 | 1 | f16-control-b1 | 0 | chunk PPL ln(PPL(Q)/PPL(base)) KL Divergence Δp RMS Same top p; Mean PPL(Q) : 6.569868 ± 0.357082; Mean PPL(Q)/PPL(base) : 1.001281 ± 0.001739; Mean PPL(Q)-PPL(base) : 0.008408 ± 0.011422; Maximum KLD: 0.155229; Same top p: 97.603 ± 0.338 % | vec K/V=q4_0 | c3e453ccd39badaf |  |
| q4-default-b1 | default | q4_0 | 1 | (writes it) | 0 | Final estimate: PPL = 6.5699 +/- 0.35708 | vec K/V=q4_0 | 5f2e7df0cc6ae4a1 | 655f8548f82e8d32 |
| q4-default-b4-vs-f16 | default | q4_0 | 4 | f16-control-b4 | 0 | chunk PPL ln(PPL(Q)/PPL(base)) KL Divergence Δp RMS Same top p; Mean PPL(Q) : 6.567870 ± 0.357019; Mean PPL(Q)/PPL(base) : 1.001136 ± 0.001521; Mean PPL(Q)-PPL(base) : 0.007455 ± 0.009993; Maximum KLD: 0.037952; Same top p: 98.386 ± 0.279 % | MMA K/V=q4_0 DIRECT ncols1={4}; vec K/V=q4_0 | ac475ab03391b04f |  |
| q4-default-b4 | default | q4_0 | 4 | (writes it) | 0 | Final estimate: PPL = 6.5679 +/- 0.35702 | MMA K/V=q4_0 DIRECT ncols1={4}; vec K/V=q4_0 | 79e44e36034a70f1 | 47127b2a09c17ae9 |
| q4-default-b64-vs-f16 | default | q4_0 | 64 | f16-control-b64 | 0 | chunk PPL ln(PPL(Q)/PPL(base)) KL Divergence Δp RMS Same top p; Mean PPL(Q) : 6.580873 ± 0.357601; Mean PPL(Q)/PPL(base) : 1.001812 ± 0.001653; Mean PPL(Q)-PPL(base) : 0.011904 ± 0.010869; Maximum KLD: 0.065082; Same top p: 97.798 ± 0.325 % | MMA K/V=q4_0 DIRECT ncols1={8}; vec K/V=q4_0 | 12b29dad9c55ec7e |  |
| q4-default-b64 | default | q4_0 | 64 | (writes it) | 0 | Final estimate: PPL = 6.5809 +/- 0.35760 | MMA K/V=q4_0 DIRECT ncols1={8}; vec K/V=q4_0 | bf871d6335892306 | f49faf691a6c07f9 |

- logits files q4-control-b1 vs q4-default-b1: BYTE-IDENTICAL
- printed statistics q4-control-b1-vs-f16 vs q4-default-b1-vs-f16: IDENTICAL
- logits files q4-control-b4 vs q4-default-b4: BYTE-IDENTICAL
- printed statistics q4-control-b4-vs-f16 vs q4-default-b4-vs-f16: IDENTICAL
- logits files q4-control-b64 vs q4-default-b64: BYTE-IDENTICAL
- printed statistics q4-control-b64-vs-f16 vs q4-default-b64-vs-f16: IDENTICAL
