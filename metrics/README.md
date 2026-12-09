# Phase 4 readiness

_Updated: 2026-12-09T19:08:31.854Z_

Phase 4 (vault contract deploy) unlocks only after ≥90 days of probe data **with** the safety floors holding. This dashboard is the public scorecard.

## Where we are

- 90-day clock started: **2026-05-09** (day 214 of 90)
- Earliest unlock: **2026-08-07** (0 days away)
- Probe rows collected: **125,274**
- Outcome patches resolved: **229,398**

## Phase 4 floors (7-day horizon)

- ❌ **ALLOW false-negative rate**: 18.46% (n=41657) — floor ≤ 2%
- ❌ **BLOCK precision**: 4.54% (n=4937) — floor ≥ 70%

**Overall: ❌ floors not yet met**

## Breakdown

### 7-day horizon
| cohort | ALLOW | WARN | BLOCK | ERROR |
|---|---|---|---|---|
| safe  |   n=40949  loss=7591  rate=18.54% |   n=5398  loss=710  rate=13.15% |   n=   6  loss=  0  rate=0.00% |   n=34821  loss=989  rate=2.84% |
| risky |   n= 708  loss= 97  rate=13.70% |   n=27789  loss=1578  rate=5.68% |   n=4931  loss=224  rate=4.54% |   n=6622  loss=2426  rate=36.64% |
| **all** | **  n=41657  loss=7688  rate=18.46%** | **  n=33187  loss=2288  rate=6.89%** | **  n=4937  loss=224  rate=4.54%** | **  n=41443  loss=3415  rate=8.24%** |

### 30-day horizon (window opens 2026-06-08)
| cohort | ALLOW | WARN | BLOCK | ERROR |
|---|---|---|---|---|
| safe  |   n=33463  loss=6429  rate=19.21% |   n=4379  loss=578  rate=13.20% |   n=   6  loss=  0  rate=0.00% |   n=34626  loss=1402  rate=4.05% |
| risky |   n= 625  loss=178  rate=28.48% |   n=24239  loss=1471  rate=6.07% |   n=4330  loss=207  rate=4.78% |   n=6506  loss=3024  rate=46.48% |
| **all** | **  n=34088  loss=6607  rate=19.38%** | **  n=28618  loss=2049  rate=7.16%** | **  n=4336  loss=207  rate=4.77%** | **  n=41132  loss=4426  rate=10.76%** |


## How to read this

- **ALLOW** = system said the pool was safe at probe time. **A LOSS row here means we missed a danger signal** (false negative).
- **BLOCK** = system flagged the pool as dangerous. **A LOSS row here means we correctly predicted a failure** (true positive).
- **WARN** = middle ground. Tracked separately.
- **safe cohort** = top-100 lowest-risk pools per probe cycle (4×/day).
- **risky cohort** = top-50 highest-risk pools (riskBps ≥ 3000) per cycle. Provides ground truth for BLOCK precision — without this cohort the precision metric is unmeasurable.

Raw data lives in [`ledger/`](../ledger/). Patches in [`ledger/outcome-patches.jsonl`](../ledger/outcome-patches.jsonl). Schema in [`docs/integration.md`](../docs/integration.md).
