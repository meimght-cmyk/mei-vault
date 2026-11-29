# Phase 4 readiness

_Updated: 2026-11-29T16:31:07.594Z_

Phase 4 (vault contract deploy) unlocks only after ≥90 days of probe data **with** the safety floors holding. This dashboard is the public scorecard.

## Where we are

- 90-day clock started: **2026-05-09** (day 204 of 90)
- Earliest unlock: **2026-08-07** (0 days away)
- Probe rows collected: **119,424**
- Outcome patches resolved: **217,848**

## Phase 4 floors (7-day horizon)

- ❌ **ALLOW false-negative rate**: 19.84% (n=38433) — floor ≤ 2%
- ❌ **BLOCK precision**: 4.59% (n=4683) — floor ≥ 70%

**Overall: ❌ floors not yet met**

## Breakdown

### 7-day horizon
| cohort | ALLOW | WARN | BLOCK | ERROR |
|---|---|---|---|---|
| safe  |   n=37760  loss=7530  rate=19.94% |   n=4962  loss=703  rate=14.17% |   n=   6  loss=  0  rate=0.00% |   n=34746  loss=981  rate=2.82% |
| risky |   n= 673  loss= 96  rate=14.26% |   n=26269  loss=1547  rate=5.89% |   n=4677  loss=215  rate=4.60% |   n=6581  loss=2387  rate=36.27% |
| **all** | **  n=38433  loss=7626  rate=19.84%** | **  n=31231  loss=2250  rate=7.20%** | **  n=4683  loss=215  rate=4.59%** | **  n=41327  loss=3368  rate=8.15%** |

### 30-day horizon (window opens 2026-06-08)
| cohort | ALLOW | WARN | BLOCK | ERROR |
|---|---|---|---|---|
| safe  |   n=30154  loss=6427  rate=21.31% |   n=3925  loss=576  rate=14.68% |   n=   6  loss=  0  rate=0.00% |   n=34389  loss=1376  rate=4.00% |
| risky |   n= 587  loss=178  rate=30.32% |   n=22651  loss=1471  rate=6.49% |   n=4060  loss=207  rate=5.10% |   n=6402  loss=2922  rate=45.64% |
| **all** | **  n=30741  loss=6605  rate=21.49%** | **  n=26576  loss=2047  rate=7.70%** | **  n=4066  loss=207  rate=5.09%** | **  n=40791  loss=4298  rate=10.54%** |


## How to read this

- **ALLOW** = system said the pool was safe at probe time. **A LOSS row here means we missed a danger signal** (false negative).
- **BLOCK** = system flagged the pool as dangerous. **A LOSS row here means we correctly predicted a failure** (true positive).
- **WARN** = middle ground. Tracked separately.
- **safe cohort** = top-100 lowest-risk pools per probe cycle (4×/day).
- **risky cohort** = top-50 highest-risk pools (riskBps ≥ 3000) per cycle. Provides ground truth for BLOCK precision — without this cohort the precision metric is unmeasurable.

Raw data lives in [`ledger/`](../ledger/). Patches in [`ledger/outcome-patches.jsonl`](../ledger/outcome-patches.jsonl). Schema in [`docs/integration.md`](../docs/integration.md).
