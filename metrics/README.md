# Phase 4 readiness

_Updated: 2026-12-25T14:59:20.737Z_

Phase 4 (vault contract deploy) unlocks only after ≥90 days of probe data **with** the safety floors holding. This dashboard is the public scorecard.

## Where we are

- 90-day clock started: **2026-05-09** (day 230 of 90)
- Earliest unlock: **2026-08-07** (0 days away)
- Probe rows collected: **134,574**
- Outcome patches resolved: **247,998**

## Phase 4 floors (7-day horizon)

- ❌ **ALLOW false-negative rate**: 16.46% (n=47074) — floor ≤ 2%
- ❌ **BLOCK precision**: 4.21% (n=5364) — floor ≥ 70%

**Overall: ❌ floors not yet met**

## Breakdown

### 7-day horizon
| cohort | ALLOW | WARN | BLOCK | ERROR |
|---|---|---|---|---|
| safe  |   n=46305  loss=7650  rate=16.52% |   n=6125  loss=711  rate=11.61% |   n=   6  loss=  0  rate=0.00% |   n=34938  loss=1004  rate=2.87% |
| risky |   n= 769  loss= 98  rate=12.74% |   n=30336  loss=1593  rate=5.25% |   n=5358  loss=226  rate=4.22% |   n=6687  loss=2490  rate=37.24% |
| **all** | **  n=47074  loss=7748  rate=16.46%** | **  n=36461  loss=2304  rate=6.32%** | **  n=5364  loss=226  rate=4.21%** | **  n=41625  loss=3494  rate=8.39%** |

### 30-day horizon (window opens 2026-06-08)
| cohort | ALLOW | WARN | BLOCK | ERROR |
|---|---|---|---|---|
| safe  |   n=38781  loss=6495  rate=16.75% |   n=5101  loss=582  rate=11.41% |   n=   6  loss=  0  rate=0.00% |   n=34786  loss=1424  rate=4.09% |
| risky |   n= 684  loss=178  rate=26.02% |   n=26754  loss=1487  rate=5.56% |   n=4761  loss=210  rate=4.41% |   n=6601  loss=3116  rate=47.20% |
| **all** | **  n=39465  loss=6673  rate=16.91%** | **  n=31855  loss=2069  rate=6.50%** | **  n=4767  loss=210  rate=4.41%** | **  n=41387  loss=4540  rate=10.97%** |


## How to read this

- **ALLOW** = system said the pool was safe at probe time. **A LOSS row here means we missed a danger signal** (false negative).
- **BLOCK** = system flagged the pool as dangerous. **A LOSS row here means we correctly predicted a failure** (true positive).
- **WARN** = middle ground. Tracked separately.
- **safe cohort** = top-100 lowest-risk pools per probe cycle (4×/day).
- **risky cohort** = top-50 highest-risk pools (riskBps ≥ 3000) per cycle. Provides ground truth for BLOCK precision — without this cohort the precision metric is unmeasurable.

Raw data lives in [`ledger/`](../ledger/). Patches in [`ledger/outcome-patches.jsonl`](../ledger/outcome-patches.jsonl). Schema in [`docs/integration.md`](../docs/integration.md).
