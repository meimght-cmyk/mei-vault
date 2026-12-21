# Phase 4 readiness

_Updated: 2026-12-21T09:38:19.596Z_

Phase 4 (vault contract deploy) unlocks only after ≥90 days of probe data **with** the safety floors holding. This dashboard is the public scorecard.

## Where we are

- 90-day clock started: **2026-05-09** (day 226 of 90)
- Earliest unlock: **2026-08-07** (0 days away)
- Probe rows collected: **132,174**
- Outcome patches resolved: **243,048**

## Phase 4 floors (7-day horizon)

- ❌ **ALLOW false-negative rate**: 16.97% (n=45561) — floor ≤ 2%
- ❌ **BLOCK precision**: 4.31% (n=5244) — floor ≥ 70%

**Overall: ❌ floors not yet met**

## Breakdown

### 7-day horizon
| cohort | ALLOW | WARN | BLOCK | ERROR |
|---|---|---|---|---|
| safe  |   n=44809  loss=7633  rate=17.03% |   n=5921  loss=711  rate=12.01% |   n=   6  loss=  0  rate=0.00% |   n=34938  loss=1004  rate=2.87% |
| risky |   n= 752  loss= 98  rate=13.03% |   n=29623  loss=1592  rate=5.37% |   n=5238  loss=226  rate=4.31% |   n=6687  loss=2490  rate=37.24% |
| **all** | **  n=45561  loss=7731  rate=16.97%** | **  n=35544  loss=2303  rate=6.48%** | **  n=5244  loss=226  rate=4.31%** | **  n=41625  loss=3494  rate=8.39%** |

### 30-day horizon (window opens 2026-06-08)
| cohort | ALLOW | WARN | BLOCK | ERROR |
|---|---|---|---|---|
| safe  |   n=37408  loss=6478  rate=17.32% |   n=4914  loss=581  rate=11.82% |   n=   6  loss=  0  rate=0.00% |   n=34746  loss=1419  rate=4.08% |
| risky |   n= 669  loss=178  rate=26.61% |   n=26101  loss=1486  rate=5.69% |   n=4649  loss=210  rate=4.52% |   n=6581  loss=3097  rate=47.06% |
| **all** | **  n=38077  loss=6656  rate=17.48%** | **  n=31015  loss=2067  rate=6.66%** | **  n=4655  loss=210  rate=4.51%** | **  n=41327  loss=4516  rate=10.93%** |


## How to read this

- **ALLOW** = system said the pool was safe at probe time. **A LOSS row here means we missed a danger signal** (false negative).
- **BLOCK** = system flagged the pool as dangerous. **A LOSS row here means we correctly predicted a failure** (true positive).
- **WARN** = middle ground. Tracked separately.
- **safe cohort** = top-100 lowest-risk pools per probe cycle (4×/day).
- **risky cohort** = top-50 highest-risk pools (riskBps ≥ 3000) per cycle. Provides ground truth for BLOCK precision — without this cohort the precision metric is unmeasurable.

Raw data lives in [`ledger/`](../ledger/). Patches in [`ledger/outcome-patches.jsonl`](../ledger/outcome-patches.jsonl). Schema in [`docs/integration.md`](../docs/integration.md).
