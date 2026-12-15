# KSR-84 — the observation was not the bottleneck

<!-- KSR81R-CORRECTION-2026-12-15:BEGIN -->
> **Correction, 15 December 2026: KSR-81R shows no second-order gain at equal compute.** Its compute-matched and larger-budget controls (P7, P8) and its compounding contrast (P13) used arms that reset their library every generation. With the library kept (KSR-143R, 40 fresh seeds, 1.001x compute), the recursive arm led by **+0.0433** (95% interval +0.0208 to +0.0659), below the study's 0.05 bar. The original files and numbers are unchanged. [Details](https://github.com/cainstudio/cain42-agi-rsi-superorganism-evidence-2026-12-14/blob/main/corrections-2026-12-15/README.md#3-ksr-81r)
<!-- KSR81R-CORRECTION-2026-12-15:END -->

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
