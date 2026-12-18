# Phase 4 readiness

_Updated: 2026-12-18T05:38:59.889Z_

Phase 4 (vault contract deploy) unlocks only after ≥90 days of probe data **with** the safety floors holding. This dashboard is the public scorecard.

## Where we are

- 90-day clock started: **2026-05-09** (day 223 of 90)
- Earliest unlock: **2026-08-07** (0 days away)
- Probe rows collected: **130,224**
- Outcome patches resolved: **239,298**

## Phase 4 floors (7-day horizon)

- ❌ **ALLOW false-negative rate**: 17.27% (n=44526) — floor ≤ 2%
- ❌ **BLOCK precision**: 4.34% (n=5163) — floor ≥ 70%

**Overall: ❌ floors not yet met**

## Breakdown

### 7-day horizon
| cohort | ALLOW | WARN | BLOCK | ERROR |
|---|---|---|---|---|
| safe  |   n=43786  loss=7591  rate=17.34% |   n=5784  loss=710  rate=12.28% |   n=   6  loss=  0  rate=0.00% |   n=34898  loss=999  rate=2.86% |
| risky |   n= 740  loss= 97  rate=13.11% |   n=29136  loss=1578  rate=5.42% |   n=5157  loss=224  rate=4.34% |   n=6667  loss=2470  rate=37.05% |
| **all** | **  n=44526  loss=7688  rate=17.27%** | **  n=34920  loss=2288  rate=6.55%** | **  n=5163  loss=224  rate=4.34%** | **  n=41565  loss=3469  rate=8.35%** |

### 30-day horizon (window opens 2026-06-08)
| cohort | ALLOW | WARN | BLOCK | ERROR |
|---|---|---|---|---|
| safe  |   n=36299  loss=6465  rate=17.81% |   n=4764  loss=581  rate=12.20% |   n=   6  loss=  0  rate=0.00% |   n=34705  loss=1413  rate=4.07% |
| risky |   n= 657  loss=178  rate=27.09% |   n=25576  loss=1486  rate=5.81% |   n=4560  loss=210  rate=4.61% |   n=6557  loss=3074  rate=46.88% |
| **all** | **  n=36956  loss=6643  rate=17.98%** | **  n=30340  loss=2067  rate=6.81%** | **  n=4566  loss=210  rate=4.60%** | **  n=41262  loss=4487  rate=10.87%** |


## How to read this

- **ALLOW** = system said the pool was safe at probe time. **A LOSS row here means we missed a danger signal** (false negative).
- **BLOCK** = system flagged the pool as dangerous. **A LOSS row here means we correctly predicted a failure** (true positive).
- **WARN** = middle ground. Tracked separately.
- **safe cohort** = top-100 lowest-risk pools per probe cycle (4×/day).
- **risky cohort** = top-50 highest-risk pools (riskBps ≥ 3000) per cycle. Provides ground truth for BLOCK precision — without this cohort the precision metric is unmeasurable.

Raw data lives in [`ledger/`](../ledger/). Patches in [`ledger/outcome-patches.jsonl`](../ledger/outcome-patches.jsonl). Schema in [`docs/integration.md`](../docs/integration.md).
