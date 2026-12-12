# Phase 4 readiness

_Updated: 2026-12-12T22:59:33.519Z_

Phase 4 (vault contract deploy) unlocks only after ≥90 days of probe data **with** the safety floors holding. This dashboard is the public scorecard.

## Where we are

- 90-day clock started: **2026-05-09** (day 217 of 90)
- Earliest unlock: **2026-08-07** (0 days away)
- Probe rows collected: **127,224**
- Outcome patches resolved: **232,998**

## Phase 4 floors (7-day horizon)

- ❌ **ALLOW false-negative rate**: 18.02% (n=42657) — floor ≤ 2%
- ❌ **BLOCK precision**: 4.47% (n=5016) — floor ≥ 70%

**Overall: ❌ floors not yet met**

## Breakdown

### 7-day horizon
| cohort | ALLOW | WARN | BLOCK | ERROR |
|---|---|---|---|---|
| safe  |   n=41938  loss=7591  rate=18.10% |   n=5532  loss=710  rate=12.83% |   n=   6  loss=  0  rate=0.00% |   n=34898  loss=999  rate=2.86% |
| risky |   n= 719  loss= 97  rate=13.49% |   n=28254  loss=1578  rate=5.59% |   n=5010  loss=224  rate=4.47% |   n=6667  loss=2470  rate=37.05% |
| **all** | **  n=42657  loss=7688  rate=18.02%** | **  n=33786  loss=2288  rate=6.77%** | **  n=5016  loss=224  rate=4.47%** | **  n=41565  loss=3469  rate=8.35%** |

### 30-day horizon (window opens 2026-06-08)
| cohort | ALLOW | WARN | BLOCK | ERROR |
|---|---|---|---|---|
| safe  |   n=34485  loss=6465  rate=18.75% |   n=4517  loss=581  rate=12.86% |   n=   6  loss=  0  rate=0.00% |   n=34666  loss=1408  rate=4.06% |
| risky |   n= 637  loss=178  rate=27.94% |   n=24726  loss=1486  rate=6.01% |   n=4414  loss=210  rate=4.76% |   n=6523  loss=3041  rate=46.62% |
| **all** | **  n=35122  loss=6643  rate=18.91%** | **  n=29243  loss=2067  rate=7.07%** | **  n=4420  loss=210  rate=4.75%** | **  n=41189  loss=4449  rate=10.80%** |


## How to read this

- **ALLOW** = system said the pool was safe at probe time. **A LOSS row here means we missed a danger signal** (false negative).
- **BLOCK** = system flagged the pool as dangerous. **A LOSS row here means we correctly predicted a failure** (true positive).
- **WARN** = middle ground. Tracked separately.
- **safe cohort** = top-100 lowest-risk pools per probe cycle (4×/day).
- **risky cohort** = top-50 highest-risk pools (riskBps ≥ 3000) per cycle. Provides ground truth for BLOCK precision — without this cohort the precision metric is unmeasurable.

Raw data lives in [`ledger/`](../ledger/). Patches in [`ledger/outcome-patches.jsonl`](../ledger/outcome-patches.jsonl). Schema in [`docs/integration.md`](../docs/integration.md).
