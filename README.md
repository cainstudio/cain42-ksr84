# KSR-84 — the observation was not the bottleneck

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL · LEVEL E: NOT ESTABLISHED**

Two results, both from raw data:

1. **KSR-81R reproduces exactly** (14/14 contrasts, 40 seeds, its verifier 15/15) — and its own raw data shows a
   **fixed human policy beats the evolving meta-policy**: 0.767 vs 0.726 (p=1.4e-03), more inventions
   (20.3 vs 17.5), and **4.1× less compute** (6,560 vs 26,715 eval_ops, p=4.6e-34). Failure-memory ablations are null.
2. **A richer diagnostic layer does not help.** 12 seeds × 5 arms: RICH − COARSE = −0.007 (p=0.66). Repairs
   succeed on retryable failures (inside-closure 0.88, duplicate 0.97) and never on
   `no_consistent_decomposition` (0/116). The ORACLE upper bound (domain known) scores 0.496 — no better than
   the arms. The binding constraint is the **repair action space**, not observability.

## Verify

```bash
python3 -I verify_ksr84_offline.py .     # 19/19 checks
python3 scripts/evolution_ksr84_ksr81r_recompute.py   # KSR-81R 14/14 from its 40 raw seeds
```

Integrity: Merkle `dc0f1c8d…`, seal OMEGA-000002017, tamper 7/7 rejected.
Independent novelty and reproduction remain **PENDING**.

CC-BY-4.0 evidence, MIT code.
