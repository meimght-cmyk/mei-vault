# Phase 4 readiness

_Updated: 2026-12-10T20:25:33.851Z_

Phase 4 (vault contract deploy) unlocks only after ≥90 days of probe data **with** the safety floors holding. This dashboard is the public scorecard.

## Where we are

- 90-day clock started: **2026-05-09** (day 215 of 90)
- Earliest unlock: **2026-08-07** (0 days away)
- Probe rows collected: **125,874**
- Outcome patches resolved: **230,598**

## Phase 4 floors (7-day horizon)

- ❌ **ALLOW false-negative rate**: 18.32% (n=41976) — floor ≤ 2%
- ❌ **BLOCK precision**: 4.51% (n=4964) — floor ≥ 70%

**Overall: ❌ floors not yet met**

## Breakdown

### 7-day horizon
| cohort | ALLOW | WARN | BLOCK | ERROR |
|---|---|---|---|---|
| safe  |   n=41265  loss=7591  rate=18.40% |   n=5439  loss=710  rate=13.05% |   n=   6  loss=  0  rate=0.00% |   n=34864  loss=996  rate=2.86% |
| risky |   n= 711  loss= 97  rate=13.64% |   n=27937  loss=1578  rate=5.65% |   n=4958  loss=224  rate=4.52% |   n=6644  loss=2447  rate=36.83% |
| **all** | **  n=41976  loss=7688  rate=18.32%** | **  n=33376  loss=2288  rate=6.86%** | **  n=4964  loss=224  rate=4.51%** | **  n=41508  loss=3443  rate=8.29%** |

### 30-day horizon (window opens 2026-06-08)
| cohort | ALLOW | WARN | BLOCK | ERROR |
|---|---|---|---|---|
| safe  |   n=33781  loss=6429  rate=19.03% |   n=4421  loss=578  rate=13.07% |   n=   6  loss=  0  rate=0.00% |   n=34666  loss=1408  rate=4.06% |
| risky |   n= 629  loss=178  rate=28.30% |   n=24390  loss=1471  rate=6.03% |   n=4358  loss=207  rate=4.75% |   n=6523  loss=3041  rate=46.62% |
| **all** | **  n=34410  loss=6607  rate=19.20%** | **  n=28811  loss=2049  rate=7.11%** | **  n=4364  loss=207  rate=4.74%** | **  n=41189  loss=4449  rate=10.80%** |


## How to read this

- **ALLOW** = system said the pool was safe at probe time. **A LOSS row here means we missed a danger signal** (false negative).
- **BLOCK** = system flagged the pool as dangerous. **A LOSS row here means we correctly predicted a failure** (true positive).
- **WARN** = middle ground. Tracked separately.
- **safe cohort** = top-100 lowest-risk pools per probe cycle (4×/day).
- **risky cohort** = top-50 highest-risk pools (riskBps ≥ 3000) per cycle. Provides ground truth for BLOCK precision — without this cohort the precision metric is unmeasurable.

Raw data lives in [`ledger/`](../ledger/). Patches in [`ledger/outcome-patches.jsonl`](../ledger/outcome-patches.jsonl). Schema in [`docs/integration.md`](../docs/integration.md).
