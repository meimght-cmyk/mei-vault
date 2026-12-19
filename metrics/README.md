# Phase 4 readiness

_Updated: 2026-12-19T06:55:34.414Z_

Phase 4 (vault contract deploy) unlocks only after ≥90 days of probe data **with** the safety floors holding. This dashboard is the public scorecard.

## Where we are

- 90-day clock started: **2026-05-09** (day 224 of 90)
- Earliest unlock: **2026-08-07** (0 days away)
- Probe rows collected: **130,974**
- Outcome patches resolved: **240,498**

## Phase 4 floors (7-day horizon)

- ❌ **ALLOW false-negative rate**: 17.22% (n=44849) — floor ≤ 2%
- ❌ **BLOCK precision**: 4.36% (n=5188) — floor ≥ 70%

**Overall: ❌ floors not yet met**

## Breakdown

### 7-day horizon
| cohort | ALLOW | WARN | BLOCK | ERROR |
|---|---|---|---|---|
| safe  |   n=44105  loss=7625  rate=17.29% |   n=5825  loss=711  rate=12.21% |   n=   6  loss=  0  rate=0.00% |   n=34938  loss=1004  rate=2.87% |
| risky |   n= 744  loss= 98  rate=13.17% |   n=29287  loss=1592  rate=5.44% |   n=5182  loss=226  rate=4.36% |   n=6687  loss=2490  rate=37.24% |
| **all** | **  n=44849  loss=7723  rate=17.22%** | **  n=35112  loss=2303  rate=6.56%** | **  n=5188  loss=226  rate=4.36%** | **  n=41625  loss=3494  rate=8.39%** |

### 30-day horizon (window opens 2026-06-08)
| cohort | ALLOW | WARN | BLOCK | ERROR |
|---|---|---|---|---|
| safe  |   n=36651  loss=6469  rate=17.65% |   n=4812  loss=581  rate=12.07% |   n=   6  loss=  0  rate=0.00% |   n=34705  loss=1413  rate=4.07% |
| risky |   n= 661  loss=178  rate=26.93% |   n=25744  loss=1486  rate=5.77% |   n=4588  loss=210  rate=4.58% |   n=6557  loss=3074  rate=46.88% |
| **all** | **  n=37312  loss=6647  rate=17.81%** | **  n=30556  loss=2067  rate=6.76%** | **  n=4594  loss=210  rate=4.57%** | **  n=41262  loss=4487  rate=10.87%** |


## How to read this

- **ALLOW** = system said the pool was safe at probe time. **A LOSS row here means we missed a danger signal** (false negative).
- **BLOCK** = system flagged the pool as dangerous. **A LOSS row here means we correctly predicted a failure** (true positive).
- **WARN** = middle ground. Tracked separately.
- **safe cohort** = top-100 lowest-risk pools per probe cycle (4×/day).
- **risky cohort** = top-50 highest-risk pools (riskBps ≥ 3000) per cycle. Provides ground truth for BLOCK precision — without this cohort the precision metric is unmeasurable.

Raw data lives in [`ledger/`](../ledger/). Patches in [`ledger/outcome-patches.jsonl`](../ledger/outcome-patches.jsonl). Schema in [`docs/integration.md`](../docs/integration.md).
