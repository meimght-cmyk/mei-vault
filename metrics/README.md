# Phase 4 readiness

_Updated: 2026-12-05T13:54:44.492Z_

Phase 4 (vault contract deploy) unlocks only after ≥90 days of probe data **with** the safety floors holding. This dashboard is the public scorecard.

## Where we are

- 90-day clock started: **2026-05-09** (day 210 of 90)
- Earliest unlock: **2026-08-07** (0 days away)
- Probe rows collected: **122,874**
- Outcome patches resolved: **224,448**

## Phase 4 floors (7-day horizon)

- ❌ **ALLOW false-negative rate**: 19.11% (n=40233) — floor ≤ 2%
- ❌ **BLOCK precision**: 4.64% (n=4825) — floor ≥ 70%

**Overall: ❌ floors not yet met**

## Breakdown

### 7-day horizon
| cohort | ALLOW | WARN | BLOCK | ERROR |
|---|---|---|---|---|
| safe  |   n=39541  loss=7591  rate=19.20% |   n=5206  loss=710  rate=13.64% |   n=   6  loss=  0  rate=0.00% |   n=34821  loss=989  rate=2.84% |
| risky |   n= 692  loss= 97  rate=14.02% |   n=27117  loss=1578  rate=5.82% |   n=4819  loss=224  rate=4.65% |   n=6622  loss=2426  rate=36.64% |
| **all** | **  n=40233  loss=7688  rate=19.11%** | **  n=32323  loss=2288  rate=7.08%** | **  n=4825  loss=224  rate=4.64%** | **  n=41443  loss=3415  rate=8.24%** |

### 30-day horizon (window opens 2026-06-08)
| cohort | ALLOW | WARN | BLOCK | ERROR |
|---|---|---|---|---|
| safe  |   n=32006  loss=6429  rate=20.09% |   n=4179  loss=578  rate=13.83% |   n=   6  loss=  0  rate=0.00% |   n=34583  loss=1398  rate=4.04% |
| risky |   n= 608  loss=178  rate=29.28% |   n=23552  loss=1471  rate=6.25% |   n=4212  loss=207  rate=4.91% |   n=6478  loss=2996  rate=46.25% |
| **all** | **  n=32614  loss=6607  rate=20.26%** | **  n=27731  loss=2049  rate=7.39%** | **  n=4218  loss=207  rate=4.91%** | **  n=41061  loss=4394  rate=10.70%** |


## How to read this

- **ALLOW** = system said the pool was safe at probe time. **A LOSS row here means we missed a danger signal** (false negative).
- **BLOCK** = system flagged the pool as dangerous. **A LOSS row here means we correctly predicted a failure** (true positive).
- **WARN** = middle ground. Tracked separately.
- **safe cohort** = top-100 lowest-risk pools per probe cycle (4×/day).
- **risky cohort** = top-50 highest-risk pools (riskBps ≥ 3000) per cycle. Provides ground truth for BLOCK precision — without this cohort the precision metric is unmeasurable.

Raw data lives in [`ledger/`](../ledger/). Patches in [`ledger/outcome-patches.jsonl`](../ledger/outcome-patches.jsonl). Schema in [`docs/integration.md`](../docs/integration.md).
