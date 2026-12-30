# Phase 4 readiness

_Updated: 2026-12-30T21:21:24.474Z_

Phase 4 (vault contract deploy) unlocks only after ≥90 days of probe data **with** the safety floors holding. This dashboard is the public scorecard.

## Where we are

- 90-day clock started: **2026-05-09** (day 235 of 90)
- Earliest unlock: **2026-08-07** (0 days away)
- Probe rows collected: **137,724**
- Outcome patches resolved: **253,698**

## Phase 4 floors (7-day horizon)

- ❌ **ALLOW false-negative rate**: 15.88% (n=48796) — floor ≤ 2%
- ❌ **BLOCK precision**: 4.11% (n=5502) — floor ≥ 70%

**Overall: ❌ floors not yet met**

## Breakdown

### 7-day horizon
| cohort | ALLOW | WARN | BLOCK | ERROR |
|---|---|---|---|---|
| safe  |   n=48007  loss=7650  rate=15.94% |   n=6379  loss=711  rate=11.15% |   n=   6  loss=  0  rate=0.00% |   n=34982  loss=1010  rate=2.89% |
| risky |   n= 789  loss= 98  rate=12.42% |   n=31161  loss=1593  rate=5.11% |   n=5496  loss=226  rate=4.11% |   n=6704  loss=2507  rate=37.40% |
| **all** | **  n=48796  loss=7748  rate=15.88%** | **  n=37540  loss=2304  rate=6.14%** | **  n=5502  loss=226  rate=4.11%** | **  n=41686  loss=3517  rate=8.44%** |

### 30-day horizon (window opens 2026-06-08)
| cohort | ALLOW | WARN | BLOCK | ERROR |
|---|---|---|---|---|
| safe  |   n=40333  loss=6550  rate=16.24% |   n=5314  loss=586  rate=11.03% |   n=   6  loss=  0  rate=0.00% |   n=34821  loss=1428  rate=4.10% |
| risky |   n= 701  loss=178  rate=25.39% |   n=27495  loss=1495  rate=5.44% |   n=4882  loss=211  rate=4.32% |   n=6622  loss=3136  rate=47.36% |
| **all** | **  n=41034  loss=6728  rate=16.40%** | **  n=32809  loss=2081  rate=6.34%** | **  n=4888  loss=211  rate=4.32%** | **  n=41443  loss=4564  rate=11.01%** |


## How to read this

- **ALLOW** = system said the pool was safe at probe time. **A LOSS row here means we missed a danger signal** (false negative).
- **BLOCK** = system flagged the pool as dangerous. **A LOSS row here means we correctly predicted a failure** (true positive).
- **WARN** = middle ground. Tracked separately.
- **safe cohort** = top-100 lowest-risk pools per probe cycle (4×/day).
- **risky cohort** = top-50 highest-risk pools (riskBps ≥ 3000) per cycle. Provides ground truth for BLOCK precision — without this cohort the precision metric is unmeasurable.

Raw data lives in [`ledger/`](../ledger/). Patches in [`ledger/outcome-patches.jsonl`](../ledger/outcome-patches.jsonl). Schema in [`docs/integration.md`](../docs/integration.md).
