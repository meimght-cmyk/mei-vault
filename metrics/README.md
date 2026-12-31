# Phase 4 readiness

_Updated: 2026-12-31T22:48:07.641Z_

Phase 4 (vault contract deploy) unlocks only after ≥90 days of probe data **with** the safety floors holding. This dashboard is the public scorecard.

## Where we are

- 90-day clock started: **2026-05-09** (day 236 of 90)
- Earliest unlock: **2026-08-07** (0 days away)
- Probe rows collected: **138,324**
- Outcome patches resolved: **255,048**

## Phase 4 floors (7-day horizon)

- ❌ **ALLOW false-negative rate**: 15.74% (n=49236) — floor ≤ 2%
- ❌ **BLOCK precision**: 4.08% (n=5537) — floor ≥ 70%

**Overall: ❌ floors not yet met**

## Breakdown

### 7-day horizon
| cohort | ALLOW | WARN | BLOCK | ERROR |
|---|---|---|---|---|
| safe  |   n=48442  loss=7650  rate=15.79% |   n=6444  loss=711  rate=11.03% |   n=   6  loss=  0  rate=0.00% |   n=34982  loss=1010  rate=2.89% |
| risky |   n= 794  loss= 98  rate=12.34% |   n=31371  loss=1593  rate=5.08% |   n=5531  loss=226  rate=4.09% |   n=6704  loss=2507  rate=37.40% |
| **all** | **  n=49236  loss=7748  rate=15.74%** | **  n=37815  loss=2304  rate=6.09%** | **  n=5537  loss=226  rate=4.08%** | **  n=41686  loss=3517  rate=8.44%** |

### 30-day horizon (window opens 2026-06-08)
| cohort | ALLOW | WARN | BLOCK | ERROR |
|---|---|---|---|---|
| safe  |   n=40685  loss=6554  rate=16.11% |   n=5362  loss=586  rate=10.93% |   n=   6  loss=  0  rate=0.00% |   n=34821  loss=1428  rate=4.10% |
| risky |   n= 705  loss=178  rate=25.25% |   n=27663  loss=1495  rate=5.40% |   n=4910  loss=211  rate=4.30% |   n=6622  loss=3136  rate=47.36% |
| **all** | **  n=41390  loss=6732  rate=16.26%** | **  n=33025  loss=2081  rate=6.30%** | **  n=4916  loss=211  rate=4.29%** | **  n=41443  loss=4564  rate=11.01%** |


## How to read this

- **ALLOW** = system said the pool was safe at probe time. **A LOSS row here means we missed a danger signal** (false negative).
- **BLOCK** = system flagged the pool as dangerous. **A LOSS row here means we correctly predicted a failure** (true positive).
- **WARN** = middle ground. Tracked separately.
- **safe cohort** = top-100 lowest-risk pools per probe cycle (4×/day).
- **risky cohort** = top-50 highest-risk pools (riskBps ≥ 3000) per cycle. Provides ground truth for BLOCK precision — without this cohort the precision metric is unmeasurable.

Raw data lives in [`ledger/`](../ledger/). Patches in [`ledger/outcome-patches.jsonl`](../ledger/outcome-patches.jsonl). Schema in [`docs/integration.md`](../docs/integration.md).
