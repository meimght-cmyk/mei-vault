# Phase 4 readiness

_Updated: 2026-12-17T04:21:15.709Z_

Phase 4 (vault contract deploy) unlocks only after ≥90 days of probe data **with** the safety floors holding. This dashboard is the public scorecard.

## Where we are

- 90-day clock started: **2026-05-09** (day 222 of 90)
- Earliest unlock: **2026-08-07** (0 days away)
- Probe rows collected: **129,624**
- Outcome patches resolved: **238,098**

## Phase 4 floors (7-day horizon)

- ❌ **ALLOW false-negative rate**: 17.41% (n=44170) — floor ≤ 2%
- ❌ **BLOCK precision**: 4.36% (n=5135) — floor ≥ 70%

**Overall: ❌ floors not yet met**

## Breakdown

### 7-day horizon
| cohort | ALLOW | WARN | BLOCK | ERROR |
|---|---|---|---|---|
| safe  |   n=43434  loss=7591  rate=17.48% |   n=5736  loss=710  rate=12.38% |   n=   6  loss=  0  rate=0.00% |   n=34898  loss=999  rate=2.86% |
| risky |   n= 736  loss= 97  rate=13.18% |   n=28968  loss=1578  rate=5.45% |   n=5129  loss=224  rate=4.37% |   n=6667  loss=2470  rate=37.05% |
| **all** | **  n=44170  loss=7688  rate=17.41%** | **  n=34704  loss=2288  rate=6.59%** | **  n=5135  loss=224  rate=4.36%** | **  n=41565  loss=3469  rate=8.35%** |

### 30-day horizon (window opens 2026-06-08)
| cohort | ALLOW | WARN | BLOCK | ERROR |
|---|---|---|---|---|
| safe  |   n=35947  loss=6465  rate=17.98% |   n=4716  loss=581  rate=12.32% |   n=   6  loss=  0  rate=0.00% |   n=34705  loss=1413  rate=4.07% |
| risky |   n= 653  loss=178  rate=27.26% |   n=25418  loss=1486  rate=5.85% |   n=4532  loss=210  rate=4.63% |   n=6547  loss=3064  rate=46.80% |
| **all** | **  n=36600  loss=6643  rate=18.15%** | **  n=30134  loss=2067  rate=6.86%** | **  n=4538  loss=210  rate=4.63%** | **  n=41252  loss=4477  rate=10.85%** |


## How to read this

- **ALLOW** = system said the pool was safe at probe time. **A LOSS row here means we missed a danger signal** (false negative).
- **BLOCK** = system flagged the pool as dangerous. **A LOSS row here means we correctly predicted a failure** (true positive).
- **WARN** = middle ground. Tracked separately.
- **safe cohort** = top-100 lowest-risk pools per probe cycle (4×/day).
- **risky cohort** = top-50 highest-risk pools (riskBps ≥ 3000) per cycle. Provides ground truth for BLOCK precision — without this cohort the precision metric is unmeasurable.

Raw data lives in [`ledger/`](../ledger/). Patches in [`ledger/outcome-patches.jsonl`](../ledger/outcome-patches.jsonl). Schema in [`docs/integration.md`](../docs/integration.md).
