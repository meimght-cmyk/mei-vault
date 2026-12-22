# Phase 4 readiness

_Updated: 2026-12-22T10:56:36.911Z_

Phase 4 (vault contract deploy) unlocks only after ≥90 days of probe data **with** the safety floors holding. This dashboard is the public scorecard.

## Where we are

- 90-day clock started: **2026-05-09** (day 227 of 90)
- Earliest unlock: **2026-08-07** (0 days away)
- Probe rows collected: **132,774**
- Outcome patches resolved: **244,248**

## Phase 4 floors (7-day horizon)

- ❌ **ALLOW false-negative rate**: 16.85% (n=45917) — floor ≤ 2%
- ❌ **BLOCK precision**: 4.29% (n=5272) — floor ≥ 70%

**Overall: ❌ floors not yet met**

## Breakdown

### 7-day horizon
| cohort | ALLOW | WARN | BLOCK | ERROR |
|---|---|---|---|---|
| safe  |   n=45161  loss=7637  rate=16.91% |   n=5969  loss=711  rate=11.91% |   n=   6  loss=  0  rate=0.00% |   n=34938  loss=1004  rate=2.87% |
| risky |   n= 756  loss= 98  rate=12.96% |   n=29791  loss=1593  rate=5.35% |   n=5266  loss=226  rate=4.29% |   n=6687  loss=2490  rate=37.24% |
| **all** | **  n=45917  loss=7735  rate=16.85%** | **  n=35760  loss=2304  rate=6.44%** | **  n=5272  loss=226  rate=4.29%** | **  n=41625  loss=3494  rate=8.39%** |

### 30-day horizon (window opens 2026-06-08)
| cohort | ALLOW | WARN | BLOCK | ERROR |
|---|---|---|---|---|
| safe  |   n=37760  loss=6483  rate=17.17% |   n=4962  loss=582  rate=11.73% |   n=   6  loss=  0  rate=0.00% |   n=34746  loss=1419  rate=4.08% |
| risky |   n= 673  loss=178  rate=26.45% |   n=26269  loss=1487  rate=5.66% |   n=4677  loss=210  rate=4.49% |   n=6581  loss=3097  rate=47.06% |
| **all** | **  n=38433  loss=6661  rate=17.33%** | **  n=31231  loss=2069  rate=6.62%** | **  n=4683  loss=210  rate=4.48%** | **  n=41327  loss=4516  rate=10.93%** |


## How to read this

- **ALLOW** = system said the pool was safe at probe time. **A LOSS row here means we missed a danger signal** (false negative).
- **BLOCK** = system flagged the pool as dangerous. **A LOSS row here means we correctly predicted a failure** (true positive).
- **WARN** = middle ground. Tracked separately.
- **safe cohort** = top-100 lowest-risk pools per probe cycle (4×/day).
- **risky cohort** = top-50 highest-risk pools (riskBps ≥ 3000) per cycle. Provides ground truth for BLOCK precision — without this cohort the precision metric is unmeasurable.

Raw data lives in [`ledger/`](../ledger/). Patches in [`ledger/outcome-patches.jsonl`](../ledger/outcome-patches.jsonl). Schema in [`docs/integration.md`](../docs/integration.md).
