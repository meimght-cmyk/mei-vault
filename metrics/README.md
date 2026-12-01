# Phase 4 readiness

_Updated: 2026-12-01T19:03:01.348Z_

Phase 4 (vault contract deploy) unlocks only after ≥90 days of probe data **with** the safety floors holding. This dashboard is the public scorecard.

## Where we are

- 90-day clock started: **2026-05-09** (day 206 of 90)
- Earliest unlock: **2026-08-07** (0 days away)
- Probe rows collected: **120,624**
- Outcome patches resolved: **220,321**

## Phase 4 floors (7-day horizon)

- ❌ **ALLOW false-negative rate**: 19.47% (n=39174) — floor ≤ 2%
- ❌ **BLOCK precision**: 4.54% (n=4739) — floor ≥ 70%

**Overall: ❌ floors not yet met**

## Breakdown

### 7-day horizon
| cohort | ALLOW | WARN | BLOCK | ERROR |
|---|---|---|---|---|
| safe  |   n=38494  loss=7530  rate=19.56% |   n=5061  loss=703  rate=13.89% |   n=   6  loss=  0  rate=0.00% |   n=34786  loss=986  rate=2.83% |
| risky |   n= 680  loss= 96  rate=14.12% |   n=26586  loss=1547  rate=5.82% |   n=4733  loss=215  rate=4.54% |   n=6601  loss=2406  rate=36.45% |
| **all** | **  n=39174  loss=7626  rate=19.47%** | **  n=31647  loss=2250  rate=7.11%** | **  n=4739  loss=215  rate=4.54%** | **  n=41387  loss=3392  rate=8.20%** |

### 30-day horizon (window opens 2026-06-08)
| cohort | ALLOW | WARN | BLOCK | ERROR |
|---|---|---|---|---|
| safe  |   n=30725  loss=6427  rate=20.92% |   n=4003  loss=576  rate=14.39% |   n=   6  loss=  0  rate=0.00% |   n=34540  loss=1394  rate=4.04% |
| risky |   n= 593  loss=178  rate=30.02% |   n=22940  loss=1471  rate=6.41% |   n=4108  loss=207  rate=5.04% |   n=6459  loss=2977  rate=46.09% |
| **all** | **  n=31318  loss=6605  rate=21.09%** | **  n=26943  loss=2047  rate=7.60%** | **  n=4114  loss=207  rate=5.03%** | **  n=40999  loss=4371  rate=10.66%** |


## How to read this

- **ALLOW** = system said the pool was safe at probe time. **A LOSS row here means we missed a danger signal** (false negative).
- **BLOCK** = system flagged the pool as dangerous. **A LOSS row here means we correctly predicted a failure** (true positive).
- **WARN** = middle ground. Tracked separately.
- **safe cohort** = top-100 lowest-risk pools per probe cycle (4×/day).
- **risky cohort** = top-50 highest-risk pools (riskBps ≥ 3000) per cycle. Provides ground truth for BLOCK precision — without this cohort the precision metric is unmeasurable.

Raw data lives in [`ledger/`](../ledger/). Patches in [`ledger/outcome-patches.jsonl`](../ledger/outcome-patches.jsonl). Schema in [`docs/integration.md`](../docs/integration.md).
