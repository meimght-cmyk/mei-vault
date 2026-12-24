# Phase 4 readiness

_Updated: 2026-12-24T13:41:08.539Z_

Phase 4 (vault contract deploy) unlocks only after ≥90 days of probe data **with** the safety floors holding. This dashboard is the public scorecard.

## Where we are

- 90-day clock started: **2026-05-09** (day 229 of 90)
- Earliest unlock: **2026-08-07** (0 days away)
- Probe rows collected: **133,974**
- Outcome patches resolved: **246,798**

## Phase 4 floors (7-day horizon)

- ❌ **ALLOW false-negative rate**: 16.58% (n=46718) — floor ≤ 2%
- ❌ **BLOCK precision**: 4.24% (n=5336) — floor ≥ 70%

**Overall: ❌ floors not yet met**

## Breakdown

### 7-day horizon
| cohort | ALLOW | WARN | BLOCK | ERROR |
|---|---|---|---|---|
| safe  |   n=45953  loss=7646  rate=16.64% |   n=6077  loss=711  rate=11.70% |   n=   6  loss=  0  rate=0.00% |   n=34938  loss=1004  rate=2.87% |
| risky |   n= 765  loss= 98  rate=12.81% |   n=30168  loss=1593  rate=5.28% |   n=5330  loss=226  rate=4.24% |   n=6687  loss=2490  rate=37.24% |
| **all** | **  n=46718  loss=7744  rate=16.58%** | **  n=36245  loss=2304  rate=6.36%** | **  n=5336  loss=226  rate=4.24%** | **  n=41625  loss=3494  rate=8.39%** |

### 30-day horizon (window opens 2026-06-08)
| cohort | ALLOW | WARN | BLOCK | ERROR |
|---|---|---|---|---|
| safe  |   n=38429  loss=6491  rate=16.89% |   n=5053  loss=582  rate=11.52% |   n=   6  loss=  0  rate=0.00% |   n=34786  loss=1424  rate=4.09% |
| risky |   n= 680  loss=178  rate=26.18% |   n=26586  loss=1487  rate=5.59% |   n=4733  loss=210  rate=4.44% |   n=6601  loss=3116  rate=47.20% |
| **all** | **  n=39109  loss=6669  rate=17.05%** | **  n=31639  loss=2069  rate=6.54%** | **  n=4739  loss=210  rate=4.43%** | **  n=41387  loss=4540  rate=10.97%** |


## How to read this

- **ALLOW** = system said the pool was safe at probe time. **A LOSS row here means we missed a danger signal** (false negative).
- **BLOCK** = system flagged the pool as dangerous. **A LOSS row here means we correctly predicted a failure** (true positive).
- **WARN** = middle ground. Tracked separately.
- **safe cohort** = top-100 lowest-risk pools per probe cycle (4×/day).
- **risky cohort** = top-50 highest-risk pools (riskBps ≥ 3000) per cycle. Provides ground truth for BLOCK precision — without this cohort the precision metric is unmeasurable.

Raw data lives in [`ledger/`](../ledger/). Patches in [`ledger/outcome-patches.jsonl`](../ledger/outcome-patches.jsonl). Schema in [`docs/integration.md`](../docs/integration.md).
