# Phase 4 readiness

_Updated: 2026-12-23T12:08:33.398Z_

Phase 4 (vault contract deploy) unlocks only after ≥90 days of probe data **with** the safety floors holding. This dashboard is the public scorecard.

## Where we are

- 90-day clock started: **2026-05-09** (day 228 of 90)
- Earliest unlock: **2026-08-07** (0 days away)
- Probe rows collected: **133,374**
- Outcome patches resolved: **245,298**

## Phase 4 floors (7-day horizon)

- ❌ **ALLOW false-negative rate**: 16.72% (n=46273) — floor ≤ 2%
- ❌ **BLOCK precision**: 4.26% (n=5300) — floor ≥ 70%

**Overall: ❌ floors not yet met**

## Breakdown

### 7-day horizon
| cohort | ALLOW | WARN | BLOCK | ERROR |
|---|---|---|---|---|
| safe  |   n=45513  loss=7641  rate=16.79% |   n=6017  loss=711  rate=11.82% |   n=   6  loss=  0  rate=0.00% |   n=34938  loss=1004  rate=2.87% |
| risky |   n= 760  loss= 98  rate=12.89% |   n=29959  loss=1593  rate=5.32% |   n=5294  loss=226  rate=4.27% |   n=6687  loss=2490  rate=37.24% |
| **all** | **  n=46273  loss=7739  rate=16.72%** | **  n=35976  loss=2304  rate=6.40%** | **  n=5300  loss=226  rate=4.26%** | **  n=41625  loss=3494  rate=8.39%** |

### 30-day horizon (window opens 2026-06-08)
| cohort | ALLOW | WARN | BLOCK | ERROR |
|---|---|---|---|---|
| safe  |   n=37989  loss=6486  rate=17.07% |   n=4993  loss=582  rate=11.66% |   n=   6  loss=  0  rate=0.00% |   n=34786  loss=1424  rate=4.09% |
| risky |   n= 675  loss=178  rate=26.37% |   n=26376  loss=1487  rate=5.64% |   n=4698  loss=210  rate=4.47% |   n=6601  loss=3116  rate=47.20% |
| **all** | **  n=38664  loss=6664  rate=17.24%** | **  n=31369  loss=2069  rate=6.60%** | **  n=4704  loss=210  rate=4.46%** | **  n=41387  loss=4540  rate=10.97%** |


## How to read this

- **ALLOW** = system said the pool was safe at probe time. **A LOSS row here means we missed a danger signal** (false negative).
- **BLOCK** = system flagged the pool as dangerous. **A LOSS row here means we correctly predicted a failure** (true positive).
- **WARN** = middle ground. Tracked separately.
- **safe cohort** = top-100 lowest-risk pools per probe cycle (4×/day).
- **risky cohort** = top-50 highest-risk pools (riskBps ≥ 3000) per cycle. Provides ground truth for BLOCK precision — without this cohort the precision metric is unmeasurable.

Raw data lives in [`ledger/`](../ledger/). Patches in [`ledger/outcome-patches.jsonl`](../ledger/outcome-patches.jsonl). Schema in [`docs/integration.md`](../docs/integration.md).
