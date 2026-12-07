# Phase 4 readiness

_Updated: 2026-12-07T16:27:12.326Z_

Phase 4 (vault contract deploy) unlocks only after ≥90 days of probe data **with** the safety floors holding. This dashboard is the public scorecard.

## Where we are

- 90-day clock started: **2026-05-09** (day 212 of 90)
- Earliest unlock: **2026-08-07** (0 days away)
- Probe rows collected: **124,074**
- Outcome patches resolved: **226,848**

## Phase 4 floors (7-day horizon)

- ❌ **ALLOW false-negative rate**: 18.78% (n=40945) — floor ≤ 2%
- ❌ **BLOCK precision**: 4.59% (n=4881) — floor ≥ 70%

**Overall: ❌ floors not yet met**

## Breakdown

### 7-day horizon
| cohort | ALLOW | WARN | BLOCK | ERROR |
|---|---|---|---|---|
| safe  |   n=40245  loss=7591  rate=18.86% |   n=5302  loss=710  rate=13.39% |   n=   6  loss=  0  rate=0.00% |   n=34821  loss=989  rate=2.84% |
| risky |   n= 700  loss= 97  rate=13.86% |   n=27453  loss=1578  rate=5.75% |   n=4875  loss=224  rate=4.59% |   n=6622  loss=2426  rate=36.64% |
| **all** | **  n=40945  loss=7688  rate=18.78%** | **  n=32755  loss=2288  rate=6.99%** | **  n=4881  loss=224  rate=4.59%** | **  n=41443  loss=3415  rate=8.24%** |

### 30-day horizon (window opens 2026-06-08)
| cohort | ALLOW | WARN | BLOCK | ERROR |
|---|---|---|---|---|
| safe  |   n=32710  loss=6429  rate=19.65% |   n=4275  loss=578  rate=13.52% |   n=   6  loss=  0  rate=0.00% |   n=34583  loss=1398  rate=4.04% |
| risky |   n= 616  loss=178  rate=28.90% |   n=23888  loss=1471  rate=6.16% |   n=4268  loss=207  rate=4.85% |   n=6478  loss=2996  rate=46.25% |
| **all** | **  n=33326  loss=6607  rate=19.83%** | **  n=28163  loss=2049  rate=7.28%** | **  n=4274  loss=207  rate=4.84%** | **  n=41061  loss=4394  rate=10.70%** |


## How to read this

- **ALLOW** = system said the pool was safe at probe time. **A LOSS row here means we missed a danger signal** (false negative).
- **BLOCK** = system flagged the pool as dangerous. **A LOSS row here means we correctly predicted a failure** (true positive).
- **WARN** = middle ground. Tracked separately.
- **safe cohort** = top-100 lowest-risk pools per probe cycle (4×/day).
- **risky cohort** = top-50 highest-risk pools (riskBps ≥ 3000) per cycle. Provides ground truth for BLOCK precision — without this cohort the precision metric is unmeasurable.

Raw data lives in [`ledger/`](../ledger/). Patches in [`ledger/outcome-patches.jsonl`](../ledger/outcome-patches.jsonl). Schema in [`docs/integration.md`](../docs/integration.md).
