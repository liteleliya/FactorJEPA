# Interaction Mining Evaluation Summary

Date: 2026-04-14

## Headline

- Structural integrity checks: PASS (no structural issues)
- Current method (delta/depth) events: 2844
- Distance-only baseline events: 1709
- Event lift vs baseline: 1135 (66.4%)

## A/B Comparison Table

| Metric | Value |
|---|---:|
| Current total events | 2844 |
| Baseline total events | 1709 |
| Overlap events | 1208 |
| New-only events | 1636 |
| Baseline-only events | 501 |
| Jaccard overlap | 0.361 |
| Increased clips | 357 |
| Decreased clips | 5 |
| Unchanged clips | 2027 |

## Quality Proxy Table (Current Method)

| Proxy bucket | Count | Share |
|---|---:|---:|
| strong_near | 1808 | 63.6% |
| strong_delta | 339 | 11.9% |
| strong_depth | 2538 | 89.2% |
| high_conf_proxy | 1614 | 56.8% |

## Manual Audit Pack

- File: interaction_manual_audit_pack.csv
- Samples: 100
  - High-confidence: 50
  - Edge-case: 50
- Includes blank reviewer columns for rapid human precision check today.

## Top Positive-Delta Clips

1. clip 000765: current=47, baseline=24, delta=23
2. clip 000596: current=34, baseline=12, delta=22
3. clip 000766: current=36, baseline=17, delta=19
4. clip 002772: current=32, baseline=14, delta=18
5. clip 002725: current=30, baseline=14, delta=16
6. clip 000928: current=19, baseline=6, delta=13
7. clip 000937: current=24, baseline=12, delta=12
8. clip 000575: current=24, baseline=13, delta=11
9. clip 000639: current=30, baseline=19, delta=11
10. clip 000976: current=19, baseline=8, delta=11
