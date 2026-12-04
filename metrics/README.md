# Phase 4 readiness

_Updated: 2026-12-04T12:40:23.631Z_

Phase 4 (vault contract deploy) unlocks only after ≥90 days of probe data **with** the safety floors holding. This dashboard is the public scorecard.

## Where we are

- 90-day clock started: **2026-05-09** (day 209 of 90)
- Earliest unlock: **2026-08-07** (0 days away)
- Probe rows collected: **122,274**
- Outcome patches resolved: **223,248**

## Phase 4 floors (7-day horizon)

- ❌ **ALLOW false-negative rate**: 19.28% (n=39877) — floor ≤ 2%
- ❌ **BLOCK precision**: 4.67% (n=4797) — floor ≥ 70%

**Overall: ❌ floors not yet met**

## Breakdown

### 7-day horizon
| cohort | ALLOW | WARN | BLOCK | ERROR |
|---|---|---|---|---|
| safe  |   n=39189  loss=7591  rate=19.37% |   n=5158  loss=710  rate=13.77% |   n=   6  loss=  0  rate=0.00% |   n=34821  loss=989  rate=2.84% |
| risky |   n= 688  loss= 97  rate=14.10% |   n=26949  loss=1578  rate=5.86% |   n=4791  loss=224  rate=4.68% |   n=6622  loss=2426  rate=36.64% |
| **all** | **  n=39877  loss=7688  rate=19.28%** | **  n=32107  loss=2288  rate=7.13%** | **  n=4797  loss=224  rate=4.67%** | **  n=41443  loss=3415  rate=8.24%** |

### 30-day horizon (window opens 2026-06-08)
| cohort | ALLOW | WARN | BLOCK | ERROR |
|---|---|---|---|---|
| safe  |   n=31654  loss=6429  rate=20.31% |   n=4131  loss=578  rate=13.99% |   n=   6  loss=  0  rate=0.00% |   n=34583  loss=1398  rate=4.04% |
| risky |   n= 604  loss=178  rate=29.47% |   n=23384  loss=1471  rate=6.29% |   n=4184  loss=207  rate=4.95% |   n=6478  loss=2996  rate=46.25% |
| **all** | **  n=32258  loss=6607  rate=20.48%** | **  n=27515  loss=2049  rate=7.45%** | **  n=4190  loss=207  rate=4.94%** | **  n=41061  loss=4394  rate=10.70%** |


## How to read this

- **ALLOW** = system said the pool was safe at probe time. **A LOSS row here means we missed a danger signal** (false negative).
- **BLOCK** = system flagged the pool as dangerous. **A LOSS row here means we correctly predicted a failure** (true positive).
- **WARN** = middle ground. Tracked separately.
- **safe cohort** = top-100 lowest-risk pools per probe cycle (4×/day).
- **risky cohort** = top-50 highest-risk pools (riskBps ≥ 3000) per cycle. Provides ground truth for BLOCK precision — without this cohort the precision metric is unmeasurable.

Raw data lives in [`ledger/`](../ledger/). Patches in [`ledger/outcome-patches.jsonl`](../ledger/outcome-patches.jsonl). Schema in [`docs/integration.md`](../docs/integration.md).
