# Phase 4 readiness

_Updated: 2026-12-29T20:01:22.383Z_

Phase 4 (vault contract deploy) unlocks only after ≥90 days of probe data **with** the safety floors holding. This dashboard is the public scorecard.

## Where we are

- 90-day clock started: **2026-05-09** (day 234 of 90)
- Earliest unlock: **2026-08-07** (0 days away)
- Probe rows collected: **137,124**
- Outcome patches resolved: **252,498**

## Phase 4 floors (7-day horizon)

- ❌ **ALLOW false-negative rate**: 15.99% (n=48444) — floor ≤ 2%
- ❌ **BLOCK precision**: 4.13% (n=5474) — floor ≥ 70%

**Overall: ❌ floors not yet met**

## Breakdown

### 7-day horizon
| cohort | ALLOW | WARN | BLOCK | ERROR |
|---|---|---|---|---|
| safe  |   n=47659  loss=7650  rate=16.05% |   n=6327  loss=711  rate=11.24% |   n=   6  loss=  0  rate=0.00% |   n=34982  loss=1010  rate=2.89% |
| risky |   n= 785  loss= 98  rate=12.48% |   n=30993  loss=1593  rate=5.14% |   n=5468  loss=226  rate=4.13% |   n=6704  loss=2507  rate=37.40% |
| **all** | **  n=48444  loss=7748  rate=15.99%** | **  n=37320  loss=2304  rate=6.17%** | **  n=5474  loss=226  rate=4.13%** | **  n=41686  loss=3517  rate=8.44%** |

### 30-day horizon (window opens 2026-06-08)
| cohort | ALLOW | WARN | BLOCK | ERROR |
|---|---|---|---|---|
| safe  |   n=39981  loss=6546  rate=16.37% |   n=5266  loss=586  rate=11.13% |   n=   6  loss=  0  rate=0.00% |   n=34821  loss=1428  rate=4.10% |
| risky |   n= 697  loss=178  rate=25.54% |   n=27327  loss=1495  rate=5.47% |   n=4854  loss=211  rate=4.35% |   n=6622  loss=3136  rate=47.36% |
| **all** | **  n=40678  loss=6724  rate=16.53%** | **  n=32593  loss=2081  rate=6.38%** | **  n=4860  loss=211  rate=4.34%** | **  n=41443  loss=4564  rate=11.01%** |


## How to read this

- **ALLOW** = system said the pool was safe at probe time. **A LOSS row here means we missed a danger signal** (false negative).
- **BLOCK** = system flagged the pool as dangerous. **A LOSS row here means we correctly predicted a failure** (true positive).
- **WARN** = middle ground. Tracked separately.
- **safe cohort** = top-100 lowest-risk pools per probe cycle (4×/day).
- **risky cohort** = top-50 highest-risk pools (riskBps ≥ 3000) per cycle. Provides ground truth for BLOCK precision — without this cohort the precision metric is unmeasurable.

Raw data lives in [`ledger/`](../ledger/). Patches in [`ledger/outcome-patches.jsonl`](../ledger/outcome-patches.jsonl). Schema in [`docs/integration.md`](../docs/integration.md).
