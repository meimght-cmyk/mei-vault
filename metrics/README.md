# Phase 4 readiness

_Updated: 2027-01-02T00:07:49.832Z_

Phase 4 (vault contract deploy) unlocks only after ≥90 days of probe data **with** the safety floors holding. This dashboard is the public scorecard.

## Where we are

- 90-day clock started: **2026-05-09** (day 238 of 90)
- Earliest unlock: **2026-08-07** (0 days away)
- Probe rows collected: **138,924**
- Outcome patches resolved: **256,248**

## Phase 4 floors (7-day horizon)

- ❌ **ALLOW false-negative rate**: 15.62% (n=49588) — floor ≤ 2%
- ❌ **BLOCK precision**: 4.06% (n=5565) — floor ≥ 70%

**Overall: ❌ floors not yet met**

## Breakdown

### 7-day horizon
| cohort | ALLOW | WARN | BLOCK | ERROR |
|---|---|---|---|---|
| safe  |   n=48790  loss=7650  rate=15.68% |   n=6496  loss=711  rate=10.95% |   n=   6  loss=  0  rate=0.00% |   n=34982  loss=1010  rate=2.89% |
| risky |   n= 798  loss= 98  rate=12.28% |   n=31539  loss=1593  rate=5.05% |   n=5559  loss=226  rate=4.07% |   n=6704  loss=2507  rate=37.40% |
| **all** | **  n=49588  loss=7748  rate=15.62%** | **  n=38035  loss=2304  rate=6.06%** | **  n=5565  loss=226  rate=4.06%** | **  n=41686  loss=3517  rate=8.44%** |

### 30-day horizon (window opens 2026-06-08)
| cohort | ALLOW | WARN | BLOCK | ERROR |
|---|---|---|---|---|
| safe  |   n=41001  loss=6558  rate=15.99% |   n=5403  loss=586  rate=10.85% |   n=   6  loss=  0  rate=0.00% |   n=34864  loss=1435  rate=4.12% |
| risky |   n= 708  loss=178  rate=25.14% |   n=27811  loss=1495  rate=5.38% |   n=4937  loss=211  rate=4.27% |   n=6644  loss=3157  rate=47.52% |
| **all** | **  n=41709  loss=6736  rate=16.15%** | **  n=33214  loss=2081  rate=6.27%** | **  n=4943  loss=211  rate=4.27%** | **  n=41508  loss=4592  rate=11.06%** |


## How to read this

- **ALLOW** = system said the pool was safe at probe time. **A LOSS row here means we missed a danger signal** (false negative).
- **BLOCK** = system flagged the pool as dangerous. **A LOSS row here means we correctly predicted a failure** (true positive).
- **WARN** = middle ground. Tracked separately.
- **safe cohort** = top-100 lowest-risk pools per probe cycle (4×/day).
- **risky cohort** = top-50 highest-risk pools (riskBps ≥ 3000) per cycle. Provides ground truth for BLOCK precision — without this cohort the precision metric is unmeasurable.

Raw data lives in [`ledger/`](../ledger/). Patches in [`ledger/outcome-patches.jsonl`](../ledger/outcome-patches.jsonl). Schema in [`docs/integration.md`](../docs/integration.md).
