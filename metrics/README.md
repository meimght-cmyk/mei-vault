# Phase 4 readiness

_Updated: 2026-12-11T21:42:16.849Z_

Phase 4 (vault contract deploy) unlocks only after ≥90 days of probe data **with** the safety floors holding. This dashboard is the public scorecard.

## Where we are

- 90-day clock started: **2026-05-09** (day 216 of 90)
- Earliest unlock: **2026-08-07** (0 days away)
- Probe rows collected: **126,624**
- Outcome patches resolved: **231,798**

## Phase 4 floors (7-day horizon)

- ❌ **ALLOW false-negative rate**: 18.17% (n=42301) — floor ≤ 2%
- ❌ **BLOCK precision**: 4.49% (n=4988) — floor ≥ 70%

**Overall: ❌ floors not yet met**

## Breakdown

### 7-day horizon
| cohort | ALLOW | WARN | BLOCK | ERROR |
|---|---|---|---|---|
| safe  |   n=41586  loss=7591  rate=18.25% |   n=5484  loss=710  rate=12.95% |   n=   6  loss=  0  rate=0.00% |   n=34898  loss=999  rate=2.86% |
| risky |   n= 715  loss= 97  rate=13.57% |   n=28087  loss=1578  rate=5.62% |   n=4982  loss=224  rate=4.50% |   n=6666  loss=2469  rate=37.04% |
| **all** | **  n=42301  loss=7688  rate=18.17%** | **  n=33571  loss=2288  rate=6.82%** | **  n=4988  loss=224  rate=4.49%** | **  n=41564  loss=3468  rate=8.34%** |

### 30-day horizon (window opens 2026-06-08)
| cohort | ALLOW | WARN | BLOCK | ERROR |
|---|---|---|---|---|
| safe  |   n=34133  loss=6465  rate=18.94% |   n=4469  loss=581  rate=13.00% |   n=   6  loss=  0  rate=0.00% |   n=34666  loss=1408  rate=4.06% |
| risky |   n= 633  loss=178  rate=28.12% |   n=24558  loss=1486  rate=6.05% |   n=4386  loss=210  rate=4.79% |   n=6523  loss=3041  rate=46.62% |
| **all** | **  n=34766  loss=6643  rate=19.11%** | **  n=29027  loss=2067  rate=7.12%** | **  n=4392  loss=210  rate=4.78%** | **  n=41189  loss=4449  rate=10.80%** |


## How to read this

- **ALLOW** = system said the pool was safe at probe time. **A LOSS row here means we missed a danger signal** (false negative).
- **BLOCK** = system flagged the pool as dangerous. **A LOSS row here means we correctly predicted a failure** (true positive).
- **WARN** = middle ground. Tracked separately.
- **safe cohort** = top-100 lowest-risk pools per probe cycle (4×/day).
- **risky cohort** = top-50 highest-risk pools (riskBps ≥ 3000) per cycle. Provides ground truth for BLOCK precision — without this cohort the precision metric is unmeasurable.

Raw data lives in [`ledger/`](../ledger/). Patches in [`ledger/outcome-patches.jsonl`](../ledger/outcome-patches.jsonl). Schema in [`docs/integration.md`](../docs/integration.md).
