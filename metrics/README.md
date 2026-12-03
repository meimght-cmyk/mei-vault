# Phase 4 readiness

_Updated: 2026-12-03T21:22:14.320Z_

Phase 4 (vault contract deploy) unlocks only after ≥90 days of probe data **with** the safety floors holding. This dashboard is the public scorecard.

## Where we are

- 90-day clock started: **2026-05-09** (day 208 of 90)
- Earliest unlock: **2026-08-07** (0 days away)
- Probe rows collected: **121,974**
- Outcome patches resolved: **222,498**

## Phase 4 floors (7-day horizon)

- ❌ **ALLOW false-negative rate**: 19.33% (n=39610) — floor ≤ 2%
- ❌ **BLOCK precision**: 4.56% (n=4776) — floor ≥ 70%

**Overall: ❌ floors not yet met**

## Breakdown

### 7-day horizon
| cohort | ALLOW | WARN | BLOCK | ERROR |
|---|---|---|---|---|
| safe  |   n=38925  loss=7561  rate=19.42% |   n=5122  loss=707  rate=13.80% |   n=   6  loss=  0  rate=0.00% |   n=34821  loss=989  rate=2.84% |
| risky |   n= 685  loss= 97  rate=14.16% |   n=26823  loss=1562  rate=5.82% |   n=4770  loss=218  rate=4.57% |   n=6622  loss=2426  rate=36.64% |
| **all** | **  n=39610  loss=7658  rate=19.33%** | **  n=31945  loss=2269  rate=7.10%** | **  n=4776  loss=218  rate=4.56%** | **  n=41443  loss=3415  rate=8.24%** |

### 30-day horizon (window opens 2026-06-08)
| cohort | ALLOW | WARN | BLOCK | ERROR |
|---|---|---|---|---|
| safe  |   n=31478  loss=6427  rate=20.42% |   n=4107  loss=576  rate=14.02% |   n=   6  loss=  0  rate=0.00% |   n=34583  loss=1398  rate=4.04% |
| risky |   n= 602  loss=178  rate=29.57% |   n=23300  loss=1471  rate=6.31% |   n=4170  loss=207  rate=4.96% |   n=6478  loss=2996  rate=46.25% |
| **all** | **  n=32080  loss=6605  rate=20.59%** | **  n=27407  loss=2047  rate=7.47%** | **  n=4176  loss=207  rate=4.96%** | **  n=41061  loss=4394  rate=10.70%** |


## How to read this

- **ALLOW** = system said the pool was safe at probe time. **A LOSS row here means we missed a danger signal** (false negative).
- **BLOCK** = system flagged the pool as dangerous. **A LOSS row here means we correctly predicted a failure** (true positive).
- **WARN** = middle ground. Tracked separately.
- **safe cohort** = top-100 lowest-risk pools per probe cycle (4×/day).
- **risky cohort** = top-50 highest-risk pools (riskBps ≥ 3000) per cycle. Provides ground truth for BLOCK precision — without this cohort the precision metric is unmeasurable.

Raw data lives in [`ledger/`](../ledger/). Patches in [`ledger/outcome-patches.jsonl`](../ledger/outcome-patches.jsonl). Schema in [`docs/integration.md`](../docs/integration.md).
