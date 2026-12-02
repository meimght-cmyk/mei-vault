# Phase 4 readiness

_Updated: 2026-12-02T20:14:36.053Z_

Phase 4 (vault contract deploy) unlocks only after ≥90 days of probe data **with** the safety floors holding. This dashboard is the public scorecard.

## Where we are

- 90-day clock started: **2026-05-09** (day 207 of 90)
- Earliest unlock: **2026-08-07** (0 days away)
- Probe rows collected: **121,374**
- Outcome patches resolved: **221,448**

## Phase 4 floors (7-day horizon)

- ❌ **ALLOW false-negative rate**: 19.40% (n=39465) — floor ≤ 2%
- ❌ **BLOCK precision**: 4.57% (n=4767) — floor ≥ 70%

**Overall: ❌ floors not yet met**

## Breakdown

### 7-day horizon
| cohort | ALLOW | WARN | BLOCK | ERROR |
|---|---|---|---|---|
| safe  |   n=38781  loss=7559  rate=19.49% |   n=5101  loss=707  rate=13.86% |   n=   6  loss=  0  rate=0.00% |   n=34786  loss=986  rate=2.83% |
| risky |   n= 684  loss= 97  rate=14.18% |   n=26754  loss=1562  rate=5.84% |   n=4761  loss=218  rate=4.58% |   n=6601  loss=2406  rate=36.45% |
| **all** | **  n=39465  loss=7656  rate=19.40%** | **  n=31855  loss=2269  rate=7.12%** | **  n=4767  loss=218  rate=4.57%** | **  n=41387  loss=3392  rate=8.20%** |

### 30-day horizon (window opens 2026-06-08)
| cohort | ALLOW | WARN | BLOCK | ERROR |
|---|---|---|---|---|
| safe  |   n=31038  loss=6427  rate=20.71% |   n=4047  loss=576  rate=14.23% |   n=   6  loss=  0  rate=0.00% |   n=34583  loss=1398  rate=4.04% |
| risky |   n= 597  loss=178  rate=29.82% |   n=23090  loss=1471  rate=6.37% |   n=4135  loss=207  rate=5.01% |   n=6478  loss=2996  rate=46.25% |
| **all** | **  n=31635  loss=6605  rate=20.88%** | **  n=27137  loss=2047  rate=7.54%** | **  n=4141  loss=207  rate=5.00%** | **  n=41061  loss=4394  rate=10.70%** |


## How to read this

- **ALLOW** = system said the pool was safe at probe time. **A LOSS row here means we missed a danger signal** (false negative).
- **BLOCK** = system flagged the pool as dangerous. **A LOSS row here means we correctly predicted a failure** (true positive).
- **WARN** = middle ground. Tracked separately.
- **safe cohort** = top-100 lowest-risk pools per probe cycle (4×/day).
- **risky cohort** = top-50 highest-risk pools (riskBps ≥ 3000) per cycle. Provides ground truth for BLOCK precision — without this cohort the precision metric is unmeasurable.

Raw data lives in [`ledger/`](../ledger/). Patches in [`ledger/outcome-patches.jsonl`](../ledger/outcome-patches.jsonl). Schema in [`docs/integration.md`](../docs/integration.md).
