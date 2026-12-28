# Phase 4 readiness

_Updated: 2026-12-28T18:35:08.343Z_

Phase 4 (vault contract deploy) unlocks only after ≥90 days of probe data **with** the safety floors holding. This dashboard is the public scorecard.

## Where we are

- 90-day clock started: **2026-05-09** (day 233 of 90)
- Earliest unlock: **2026-08-07** (0 days away)
- Probe rows collected: **136,524**
- Outcome patches resolved: **251,148**

## Phase 4 floors (7-day horizon)

- ❌ **ALLOW false-negative rate**: 16.11% (n=48092) — floor ≤ 2%
- ❌ **BLOCK precision**: 4.15% (n=5446) — floor ≥ 70%

**Overall: ❌ floors not yet met**

## Breakdown

### 7-day horizon
| cohort | ALLOW | WARN | BLOCK | ERROR |
|---|---|---|---|---|
| safe  |   n=47311  loss=7650  rate=16.17% |   n=6275  loss=711  rate=11.33% |   n=   6  loss=  0  rate=0.00% |   n=34982  loss=1010  rate=2.89% |
| risky |   n= 781  loss= 98  rate=12.55% |   n=30825  loss=1593  rate=5.17% |   n=5440  loss=226  rate=4.15% |   n=6704  loss=2507  rate=37.40% |
| **all** | **  n=48092  loss=7748  rate=16.11%** | **  n=37100  loss=2304  rate=6.21%** | **  n=5446  loss=226  rate=4.15%** | **  n=41686  loss=3517  rate=8.44%** |

### 30-day horizon (window opens 2026-06-08)
| cohort | ALLOW | WARN | BLOCK | ERROR |
|---|---|---|---|---|
| safe  |   n=39541  loss=6541  rate=16.54% |   n=5206  loss=586  rate=11.26% |   n=   6  loss=  0  rate=0.00% |   n=34821  loss=1428  rate=4.10% |
| risky |   n= 692  loss=178  rate=25.72% |   n=27117  loss=1495  rate=5.51% |   n=4819  loss=211  rate=4.38% |   n=6622  loss=3136  rate=47.36% |
| **all** | **  n=40233  loss=6719  rate=16.70%** | **  n=32323  loss=2081  rate=6.44%** | **  n=4825  loss=211  rate=4.37%** | **  n=41443  loss=4564  rate=11.01%** |


## How to read this

- **ALLOW** = system said the pool was safe at probe time. **A LOSS row here means we missed a danger signal** (false negative).
- **BLOCK** = system flagged the pool as dangerous. **A LOSS row here means we correctly predicted a failure** (true positive).
- **WARN** = middle ground. Tracked separately.
- **safe cohort** = top-100 lowest-risk pools per probe cycle (4×/day).
- **risky cohort** = top-50 highest-risk pools (riskBps ≥ 3000) per cycle. Provides ground truth for BLOCK precision — without this cohort the precision metric is unmeasurable.

Raw data lives in [`ledger/`](../ledger/). Patches in [`ledger/outcome-patches.jsonl`](../ledger/outcome-patches.jsonl). Schema in [`docs/integration.md`](../docs/integration.md).
