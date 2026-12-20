# Phase 4 readiness

_Updated: 2026-12-20T08:13:17.640Z_

Phase 4 (vault contract deploy) unlocks only after ≥90 days of probe data **with** the safety floors holding. This dashboard is the public scorecard.

## Where we are

- 90-day clock started: **2026-05-09** (day 225 of 90)
- Earliest unlock: **2026-08-07** (0 days away)
- Probe rows collected: **131,574**
- Outcome patches resolved: **241,698**

## Phase 4 floors (7-day horizon)

- ❌ **ALLOW false-negative rate**: 17.09% (n=45205) — floor ≤ 2%
- ❌ **BLOCK precision**: 4.33% (n=5216) — floor ≥ 70%

**Overall: ❌ floors not yet met**

## Breakdown

### 7-day horizon
| cohort | ALLOW | WARN | BLOCK | ERROR |
|---|---|---|---|---|
| safe  |   n=44457  loss=7629  rate=17.16% |   n=5873  loss=711  rate=12.11% |   n=   6  loss=  0  rate=0.00% |   n=34938  loss=1004  rate=2.87% |
| risky |   n= 748  loss= 98  rate=13.10% |   n=29455  loss=1592  rate=5.40% |   n=5210  loss=226  rate=4.34% |   n=6687  loss=2490  rate=37.24% |
| **all** | **  n=45205  loss=7727  rate=17.09%** | **  n=35328  loss=2303  rate=6.52%** | **  n=5216  loss=226  rate=4.33%** | **  n=41625  loss=3494  rate=8.39%** |

### 30-day horizon (window opens 2026-06-08)
| cohort | ALLOW | WARN | BLOCK | ERROR |
|---|---|---|---|---|
| safe  |   n=37003  loss=6473  rate=17.49% |   n=4860  loss=581  rate=11.95% |   n=   6  loss=  0  rate=0.00% |   n=34705  loss=1413  rate=4.07% |
| risky |   n= 665  loss=178  rate=26.77% |   n=25912  loss=1486  rate=5.73% |   n=4616  loss=210  rate=4.55% |   n=6557  loss=3074  rate=46.88% |
| **all** | **  n=37668  loss=6651  rate=17.66%** | **  n=30772  loss=2067  rate=6.72%** | **  n=4622  loss=210  rate=4.54%** | **  n=41262  loss=4487  rate=10.87%** |


## How to read this

- **ALLOW** = system said the pool was safe at probe time. **A LOSS row here means we missed a danger signal** (false negative).
- **BLOCK** = system flagged the pool as dangerous. **A LOSS row here means we correctly predicted a failure** (true positive).
- **WARN** = middle ground. Tracked separately.
- **safe cohort** = top-100 lowest-risk pools per probe cycle (4×/day).
- **risky cohort** = top-50 highest-risk pools (riskBps ≥ 3000) per cycle. Provides ground truth for BLOCK precision — without this cohort the precision metric is unmeasurable.

Raw data lives in [`ledger/`](../ledger/). Patches in [`ledger/outcome-patches.jsonl`](../ledger/outcome-patches.jsonl). Schema in [`docs/integration.md`](../docs/integration.md).
