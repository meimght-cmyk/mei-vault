# Phase 4 readiness

_Updated: 2026-12-08T17:50:53.349Z_

Phase 4 (vault contract deploy) unlocks only after ≥90 days of probe data **with** the safety floors holding. This dashboard is the public scorecard.

## Where we are

- 90-day clock started: **2026-05-09** (day 213 of 90)
- Earliest unlock: **2026-08-07** (0 days away)
- Probe rows collected: **124,674**
- Outcome patches resolved: **228,198**

## Phase 4 floors (7-day horizon)

- ❌ **ALLOW false-negative rate**: 18.61% (n=41301) — floor ≤ 2%
- ❌ **BLOCK precision**: 4.56% (n=4909) — floor ≥ 70%

**Overall: ❌ floors not yet met**

## Breakdown

### 7-day horizon
| cohort | ALLOW | WARN | BLOCK | ERROR |
|---|---|---|---|---|
| safe  |   n=40597  loss=7591  rate=18.70% |   n=5350  loss=710  rate=13.27% |   n=   6  loss=  0  rate=0.00% |   n=34821  loss=989  rate=2.84% |
| risky |   n= 704  loss= 97  rate=13.78% |   n=27621  loss=1578  rate=5.71% |   n=4903  loss=224  rate=4.57% |   n=6622  loss=2426  rate=36.64% |
| **all** | **  n=41301  loss=7688  rate=18.61%** | **  n=32971  loss=2288  rate=6.94%** | **  n=4909  loss=224  rate=4.56%** | **  n=41443  loss=3415  rate=8.24%** |

### 30-day horizon (window opens 2026-06-08)
| cohort | ALLOW | WARN | BLOCK | ERROR |
|---|---|---|---|---|
| safe  |   n=33150  loss=6429  rate=19.39% |   n=4335  loss=578  rate=13.33% |   n=   6  loss=  0  rate=0.00% |   n=34583  loss=1398  rate=4.04% |
| risky |   n= 621  loss=178  rate=28.66% |   n=24098  loss=1471  rate=6.10% |   n=4303  loss=207  rate=4.81% |   n=6478  loss=2996  rate=46.25% |
| **all** | **  n=33771  loss=6607  rate=19.56%** | **  n=28433  loss=2049  rate=7.21%** | **  n=4309  loss=207  rate=4.80%** | **  n=41061  loss=4394  rate=10.70%** |


## How to read this

- **ALLOW** = system said the pool was safe at probe time. **A LOSS row here means we missed a danger signal** (false negative).
- **BLOCK** = system flagged the pool as dangerous. **A LOSS row here means we correctly predicted a failure** (true positive).
- **WARN** = middle ground. Tracked separately.
- **safe cohort** = top-100 lowest-risk pools per probe cycle (4×/day).
- **risky cohort** = top-50 highest-risk pools (riskBps ≥ 3000) per cycle. Provides ground truth for BLOCK precision — without this cohort the precision metric is unmeasurable.

Raw data lives in [`ledger/`](../ledger/). Patches in [`ledger/outcome-patches.jsonl`](../ledger/outcome-patches.jsonl). Schema in [`docs/integration.md`](../docs/integration.md).
