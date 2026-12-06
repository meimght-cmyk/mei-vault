# Phase 4 readiness

_Updated: 2026-12-06T15:10:44.331Z_

Phase 4 (vault contract deploy) unlocks only after ≥90 days of probe data **with** the safety floors holding. This dashboard is the public scorecard.

## Where we are

- 90-day clock started: **2026-05-09** (day 211 of 90)
- Earliest unlock: **2026-08-07** (0 days away)
- Probe rows collected: **123,474**
- Outcome patches resolved: **225,648**

## Phase 4 floors (7-day horizon)

- ❌ **ALLOW false-negative rate**: 18.94% (n=40589) — floor ≤ 2%
- ❌ **BLOCK precision**: 4.62% (n=4853) — floor ≥ 70%

**Overall: ❌ floors not yet met**

## Breakdown

### 7-day horizon
| cohort | ALLOW | WARN | BLOCK | ERROR |
|---|---|---|---|---|
| safe  |   n=39893  loss=7591  rate=19.03% |   n=5254  loss=710  rate=13.51% |   n=   6  loss=  0  rate=0.00% |   n=34821  loss=989  rate=2.84% |
| risky |   n= 696  loss= 97  rate=13.94% |   n=27285  loss=1578  rate=5.78% |   n=4847  loss=224  rate=4.62% |   n=6622  loss=2426  rate=36.64% |
| **all** | **  n=40589  loss=7688  rate=18.94%** | **  n=32539  loss=2288  rate=7.03%** | **  n=4853  loss=224  rate=4.62%** | **  n=41443  loss=3415  rate=8.24%** |

### 30-day horizon (window opens 2026-06-08)
| cohort | ALLOW | WARN | BLOCK | ERROR |
|---|---|---|---|---|
| safe  |   n=32358  loss=6429  rate=19.87% |   n=4227  loss=578  rate=13.67% |   n=   6  loss=  0  rate=0.00% |   n=34583  loss=1398  rate=4.04% |
| risky |   n= 612  loss=178  rate=29.08% |   n=23720  loss=1471  rate=6.20% |   n=4240  loss=207  rate=4.88% |   n=6478  loss=2996  rate=46.25% |
| **all** | **  n=32970  loss=6607  rate=20.04%** | **  n=27947  loss=2049  rate=7.33%** | **  n=4246  loss=207  rate=4.88%** | **  n=41061  loss=4394  rate=10.70%** |


## How to read this

- **ALLOW** = system said the pool was safe at probe time. **A LOSS row here means we missed a danger signal** (false negative).
- **BLOCK** = system flagged the pool as dangerous. **A LOSS row here means we correctly predicted a failure** (true positive).
- **WARN** = middle ground. Tracked separately.
- **safe cohort** = top-100 lowest-risk pools per probe cycle (4×/day).
- **risky cohort** = top-50 highest-risk pools (riskBps ≥ 3000) per cycle. Provides ground truth for BLOCK precision — without this cohort the precision metric is unmeasurable.

Raw data lives in [`ledger/`](../ledger/). Patches in [`ledger/outcome-patches.jsonl`](../ledger/outcome-patches.jsonl). Schema in [`docs/integration.md`](../docs/integration.md).
