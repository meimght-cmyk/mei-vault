# Phase 4 readiness

_Updated: 2026-11-30T17:45:06.323Z_

Phase 4 (vault contract deploy) unlocks only after ≥90 days of probe data **with** the safety floors holding. This dashboard is the public scorecard.

## Where we are

- 90-day clock started: **2026-05-09** (day 205 of 90)
- Earliest unlock: **2026-08-07** (0 days away)
- Probe rows collected: **120,024**
- Outcome patches resolved: **219,048**

## Phase 4 floors (7-day horizon)

- ❌ **ALLOW false-negative rate**: 19.68% (n=38753) — floor ≤ 2%
- ❌ **BLOCK precision**: 4.56% (n=4711) — floor ≥ 70%

**Overall: ❌ floors not yet met**

## Breakdown

### 7-day horizon
| cohort | ALLOW | WARN | BLOCK | ERROR |
|---|---|---|---|---|
| safe  |   n=38077  loss=7530  rate=19.78% |   n=5005  loss=703  rate=14.05% |   n=   6  loss=  0  rate=0.00% |   n=34786  loss=986  rate=2.83% |
| risky |   n= 676  loss= 96  rate=14.20% |   n=26418  loss=1547  rate=5.86% |   n=4705  loss=215  rate=4.57% |   n=6601  loss=2406  rate=36.45% |
| **all** | **  n=38753  loss=7626  rate=19.68%** | **  n=31423  loss=2250  rate=7.16%** | **  n=4711  loss=215  rate=4.56%** | **  n=41387  loss=3392  rate=8.20%** |

### 30-day horizon (window opens 2026-06-08)
| cohort | ALLOW | WARN | BLOCK | ERROR |
|---|---|---|---|---|
| safe  |   n=30463  loss=6427  rate=21.10% |   n=3970  loss=576  rate=14.51% |   n=   6  loss=  0  rate=0.00% |   n=34435  loss=1379  rate=4.00% |
| risky |   n= 590  loss=178  rate=30.17% |   n=22807  loss=1471  rate=6.45% |   n=4087  loss=207  rate=5.06% |   n=6416  loss=2935  rate=45.75% |
| **all** | **  n=31053  loss=6605  rate=21.27%** | **  n=26777  loss=2047  rate=7.64%** | **  n=4093  loss=207  rate=5.06%** | **  n=40851  loss=4314  rate=10.56%** |


## How to read this

- **ALLOW** = system said the pool was safe at probe time. **A LOSS row here means we missed a danger signal** (false negative).
- **BLOCK** = system flagged the pool as dangerous. **A LOSS row here means we correctly predicted a failure** (true positive).
- **WARN** = middle ground. Tracked separately.
- **safe cohort** = top-100 lowest-risk pools per probe cycle (4×/day).
- **risky cohort** = top-50 highest-risk pools (riskBps ≥ 3000) per cycle. Provides ground truth for BLOCK precision — without this cohort the precision metric is unmeasurable.

Raw data lives in [`ledger/`](../ledger/). Patches in [`ledger/outcome-patches.jsonl`](../ledger/outcome-patches.jsonl). Schema in [`docs/integration.md`](../docs/integration.md).
