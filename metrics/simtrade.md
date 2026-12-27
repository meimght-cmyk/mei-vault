# Sim-trade P&L

_Updated: 2026-12-27T17:16:01.080Z_

Conservative simulation of "what would real capital have done if it had followed our signals." No fees assumed — we don't claim ungrounded gains.

## Model

| Condition | Assumed P&L |
|---|---|
| LOSS patch landed for entry | **-50%** (-5000 bps) |
| No LOSS but pool errors at horizon | **-20%** (-2000 bps) |
| Otherwise | **−Δ tvlDriftBps** (LP value tracks TVL drift) |

Horizon: 7 days.

## Real intents (the strategy as actually deployed)

These are the strategy intents the system actually produced. Equal-weight $1 per entry.

| intent | protocol | pool | entry decision | age | P&L | label |
|---|---|---|---|---|---|---|
| `spot-swap-base-2026-05-29-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 212.5d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-05-29-001` | kumbaya | `0x6bD9eeF2…` | ALLOW | 212.5d | 0.00% | stable/up |
| `spot-swap-base-2026-05-29-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 212.5d | 0.00% | stable/up |
| `spot-swap-base-2026-06-09-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 200.7d | -3.84% | TVL drift down |
| `passive-lp-kumbaya-2026-06-09-001` | kumbaya | `0x6bD9eeF2…` | ALLOW | 200.7d | 0.00% | stable/up |
| `spot-swap-base-2026-06-09-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 200.7d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-05-18-001` | kumbaya | `0x6bD9eeF2…` | ALLOW | 223.2d | 0.00% | stable/up |
| `spot-swap-base-2026-05-27-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 214.5d | 0.00% | stable/up |
| `spot-swap-base-2026-05-27-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 214.5d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-05-27-001` | kumbaya | `0x6bD9eeF2…` | ALLOW | 214.5d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-06-07-001` | kumbaya | `0x6bD9eeF2…` | ALLOW | 202.7d | 0.00% | stable/up |
| `spot-swap-base-2026-06-07-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 202.7d | 0.00% | stable/up |
| `spot-swap-base-2026-06-07-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 202.7d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-05-20-001` | kumbaya | `0x6bD9eeF2…` | ALLOW | 220.6d | 0.00% | stable/up |
| `spot-swap-base-2026-11-10-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 46.8d | 0.00% | stable/up |
| `spot-swap-base-2026-11-10-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 46.8d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-11-10-001` | kumbaya | `0x6bD9eeF2…` | WARN | 46.8d | 0.00% | stable/up |
| `spot-swap-base-2026-12-08-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 18.9d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-12-08-001` | kumbaya | `0x6bD9eeF2…` | WARN | 18.9d | 0.00% | stable/up |
| `spot-swap-base-2026-12-08-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 18.9d | 0.00% | stable/up |
| `spot-swap-base-2026-09-24-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 94.2d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-09-24-001` | kumbaya | `0x6bD9eeF2…` | WARN | 94.2d | 0.00% | stable/up |
| `spot-swap-base-2026-09-24-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 94.2d | 0.00% | stable/up |
| `spot-swap-base-2026-11-17-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 40.2d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-11-17-001` | kumbaya | `0x6bD9eeF2…` | WARN | 40.2d | 0.00% | stable/up |
| `spot-swap-base-2026-11-17-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 40.2d | 0.00% | stable/up |
| `spot-swap-base-2026-11-28-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 29d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-11-28-001` | kumbaya | `0x6bD9eeF2…` | WARN | 29d | 0.00% | stable/up |
| `spot-swap-base-2026-11-28-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 29d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-09-23-001` | kumbaya | `0x6bD9eeF2…` | WARN | 95.2d | 0.00% | stable/up |
| `spot-swap-base-2026-09-23-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 95.2d | 0.00% | stable/up |
| `spot-swap-base-2026-09-23-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 95.2d | 0.00% | stable/up |
| `spot-swap-base-2026-11-21-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 36.1d | -0.03% | TVL drift down |
| `passive-lp-kumbaya-2026-11-21-001` | kumbaya | `0x6bD9eeF2…` | WARN | 36.1d | 0.00% | stable/up |
| `spot-swap-base-2026-11-21-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 36.1d | 0.00% | stable/up |
| `spot-swap-base-2026-12-06-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 20.9d | 0.00% | stable/up |
| `spot-swap-base-2026-12-06-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 20.9d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-12-06-001` | kumbaya | `0x6bD9eeF2…` | WARN | 20.9d | 0.00% | stable/up |
| `spot-swap-base-2026-09-15-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 103.6d | 0.00% | stable/up |
| `spot-swap-base-2026-09-15-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 103.6d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-09-15-001` | kumbaya | `0x6bD9eeF2…` | WARN | 103.6d | 0.00% | stable/up |
| `spot-swap-base-2026-12-01-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 25.9d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-12-01-001` | kumbaya | `0x6bD9eeF2…` | WARN | 25.9d | 0.00% | stable/up |
| `spot-swap-base-2026-12-01-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 25.9d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-11-26-001` | kumbaya | `0x6bD9eeF2…` | WARN | 31d | 0.00% | stable/up |
| `spot-swap-base-2026-11-26-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 31d | 0.00% | stable/up |
| `spot-swap-base-2026-11-26-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 31d | 0.00% | stable/up |
| `spot-swap-base-2026-09-12-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 105.6d | -20.00% | unexitable (errored) |
| `passive-lp-kumbaya-2026-09-12-001` | kumbaya | `0x6bD9eeF2…` | WARN | 105.6d | 0.00% | stable/up |
| `spot-swap-base-2026-09-12-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 105.6d | -20.00% | unexitable (errored) |
| `passive-lp-kumbaya-2026-11-19-001` | kumbaya | `0x6bD9eeF2…` | WARN | 38.1d | 0.00% | stable/up |
| `spot-swap-base-2026-11-19-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 38.1d | 0.00% | stable/up |
| `spot-swap-base-2026-11-19-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 38.1d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-05-21-001` | kumbaya | `0x6bD9eeF2…` | ALLOW | 219.6d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-06-06-001` | kumbaya | `0x6bD9eeF2…` | ALLOW | 204.3d | 0.00% | stable/up |
| `spot-swap-base-2026-06-06-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 204.3d | 0.00% | stable/up |
| `spot-swap-base-2026-06-06-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 204.3d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-05-19-001` | kumbaya | `0x6bD9eeF2…` | ALLOW | 221.7d | 0.00% | stable/up |
| `spot-swap-base-2026-06-01-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 209.4d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-06-01-001` | kumbaya | `0x6bD9eeF2…` | ALLOW | 209.4d | 0.00% | stable/up |
| `spot-swap-base-2026-06-01-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 209.4d | 0.00% | stable/up |
| `spot-swap-base-2026-05-26-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 215.5d | 0.00% | stable/up |
| `spot-swap-base-2026-05-26-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 215.5d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-05-26-001` | kumbaya | `0x6bD9eeF2…` | ALLOW | 215.5d | 0.03% | stable/up |
| `spot-swap-base-2026-06-08-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 201.7d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-06-08-001` | kumbaya | `0x6bD9eeF2…` | ALLOW | 201.7d | 0.00% | stable/up |
| `spot-swap-base-2026-06-08-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 201.7d | 0.00% | stable/up |
| `spot-swap-base-2026-05-28-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 213.5d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-05-28-001` | kumbaya | `0x6bD9eeF2…` | ALLOW | 213.5d | 0.00% | stable/up |
| `spot-swap-base-2026-05-28-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 213.5d | 0.00% | stable/up |
| `spot-swap-base-2026-06-30-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 179.8d | 0.00% | flat |
| `spot-swap-base-2026-06-30-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 179.8d | 0.00% | flat |
| `passive-lp-kumbaya-2026-06-30-001` | kumbaya | `0x6bD9eeF2…` | ALLOW | 179.8d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-11-27-001` | kumbaya | `0x6bD9eeF2…` | WARN | 30d | 0.00% | stable/up |
| `spot-swap-base-2026-11-27-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 30d | 0.00% | stable/up |
| `spot-swap-base-2026-11-27-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 30d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-11-18-001` | kumbaya | `0x6bD9eeF2…` | WARN | 39.2d | 0.00% | stable/up |
| `spot-swap-base-2026-11-18-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 39.2d | 0.00% | stable/up |
| `spot-swap-base-2026-11-18-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 39.2d | 0.00% | stable/up |
| `spot-swap-base-2026-09-13-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 104.6d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-09-13-001` | kumbaya | `0x6bD9eeF2…` | WARN | 104.6d | 0.00% | stable/up |
| `spot-swap-base-2026-09-13-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 104.6d | 0.00% | stable/up |
| `spot-swap-base-2026-12-07-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 19.9d | 0.00% | stable/up |
| `spot-swap-base-2026-12-07-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 19.9d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-12-07-001` | kumbaya | `0x6bD9eeF2…` | WARN | 19.9d | 0.00% | stable/up |
| `spot-swap-base-2026-11-20-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 37.1d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-11-20-001` | kumbaya | `0x6bD9eeF2…` | WARN | 37.1d | 0.00% | stable/up |
| `spot-swap-base-2026-11-20-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 37.1d | 0.00% | stable/up |
| `spot-swap-base-2026-11-16-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 41.2d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-11-16-001` | kumbaya | `0x6bD9eeF2…` | WARN | 41.2d | 0.00% | stable/up |
| `spot-swap-base-2026-11-16-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 41.2d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-09-22-001` | kumbaya | `0x6bD9eeF2…` | WARN | 96.2d | -20.00% | unexitable (errored) |
| `spot-swap-base-2026-09-22-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 96.2d | -20.00% | unexitable (errored) |
| `spot-swap-base-2026-09-22-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 96.2d | -20.00% | unexitable (errored) |
| `spot-swap-base-2026-11-29-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 28d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-11-29-001` | kumbaya | `0x6bD9eeF2…` | WARN | 28d | 0.00% | stable/up |
| `spot-swap-base-2026-11-29-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 28d | 0.00% | stable/up |
| `spot-swap-base-2026-11-11-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 45.7d | 0.00% | stable/up |
| `spot-swap-base-2026-11-11-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 45.7d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-11-11-001` | kumbaya | `0x6bD9eeF2…` | WARN | 45.7d | 0.00% | stable/up |
| `spot-swap-base-2026-12-09-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 17.9d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-12-09-001` | kumbaya | `0x6bD9eeF2…` | WARN | 17.9d | 0.00% | stable/up |
| `spot-swap-base-2026-12-09-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 17.9d | 0.00% | stable/up |
| `spot-swap-base-2026-09-25-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 93.2d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-09-25-001` | kumbaya | `0x6bD9eeF2…` | WARN | 93.2d | 0.00% | stable/up |
| `spot-swap-base-2026-09-25-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 93.2d | 0.00% | stable/up |
| `spot-swap-base-2026-07-06-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 174.3d | 0.00% | flat |
| `spot-swap-base-2026-07-06-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 174.3d | 0.00% | flat |
| `passive-lp-kumbaya-2026-07-06-001` | kumbaya | `0x6bD9eeF2…` | ALLOW | 174.3d | 0.00% | stable/up |
| `spot-swap-base-2026-07-01-001` | uniswap-v3-base | `0x94bfc057…` | ERROR | 178.8d | 0.00% | flat |
| `passive-lp-kumbaya-2026-07-01-001` | kumbaya | `0x6bD9eeF2…` | ERROR | 178.8d | 0.00% | flat |
| `spot-swap-base-2026-07-01-002` | uniswap-v3-base | `0x46880b40…` | ERROR | 178.8d | 0.00% | flat |
| `spot-swap-base-2026-07-08-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 172.3d | 0.00% | flat |
| `passive-lp-kumbaya-2026-07-08-001` | kumbaya | `0x6bD9eeF2…` | ALLOW | 172.3d | 0.00% | stable/up |
| `spot-swap-base-2026-07-08-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 172.3d | 0.00% | flat |
| `passive-lp-kumbaya-2026-07-30-001` | kumbaya | `0x6bD9eeF2…` | WARN | 150.4d | 0.00% | stable/up |
| `spot-swap-base-2026-07-30-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 150.4d | 0.00% | flat |
| `spot-swap-base-2026-07-30-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 150.4d | 0.00% | flat |
| `spot-swap-base-2026-10-27-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 60.6d | 0.00% | stable/up |
| `spot-swap-base-2026-10-27-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 60.6d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-10-27-001` | kumbaya | `0x6bD9eeF2…` | WARN | 60.6d | 0.00% | stable/up |
| `spot-swap-base-2026-10-18-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 70d | 0.00% | stable/up |
| `spot-swap-base-2026-10-18-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 70d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-10-18-001` | kumbaya | `0x6bD9eeF2…` | WARN | 70d | 0.00% | stable/up |
| `spot-swap-base-2026-08-13-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 135.9d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-08-13-001` | kumbaya | `0x6bD9eeF2…` | WARN | 135.9d | 0.00% | stable/up |
| `spot-swap-base-2026-08-13-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 135.9d | 0.00% | stable/up |
| `spot-swap-base-2026-10-20-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 68d | -50.00% | LOSS (patch) |
| `passive-lp-kumbaya-2026-10-20-001` | kumbaya | `0x6bD9eeF2…` | WARN | 68d | -20.00% | unexitable (errored) |
| `spot-swap-base-2026-10-20-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 68d | -50.00% | LOSS (patch) |
| `passive-lp-kumbaya-2026-08-14-001` | kumbaya | `0x6bD9eeF2…` | WARN | 134.9d | 0.00% | stable/up |
| `spot-swap-base-2026-08-14-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 134.9d | 0.00% | stable/up |
| `spot-swap-base-2026-08-14-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 134.9d | 0.00% | stable/up |
| `spot-swap-base-2026-10-16-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 72.3d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-10-16-001` | kumbaya | `0x6bD9eeF2…` | WARN | 72.3d | 0.00% | stable/up |
| `spot-swap-base-2026-10-16-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 72.3d | 0.00% | stable/up |
| `spot-swap-base-2026-08-22-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 127.5d | 0.00% | stable/up |
| `spot-swap-base-2026-08-22-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 127.5d | -0.27% | TVL drift down |
| `passive-lp-kumbaya-2026-08-22-001` | kumbaya | `0x6bD9eeF2…` | WARN | 127.5d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-10-11-001` | kumbaya | `0x6bD9eeF2…` | WARN | 77.4d | 0.00% | stable/up |
| `spot-swap-base-2026-10-11-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 77.4d | -20.00% | unexitable (errored) |
| `spot-swap-base-2026-10-11-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 77.4d | 0.00% | stable/up |
| `spot-swap-base-2026-08-25-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 124.5d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-08-25-001` | kumbaya | `0x6bD9eeF2…` | WARN | 124.5d | 0.00% | stable/up |
| `spot-swap-base-2026-08-25-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 124.5d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-07-31-001` | kumbaya | `0x6bD9eeF2…` | WARN | 149.4d | 0.00% | stable/up |
| `spot-swap-base-2026-07-31-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 149.4d | 0.00% | flat |
| `spot-swap-base-2026-07-31-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 149.4d | 0.00% | flat |
| `spot-swap-base-2026-07-09-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 171.3d | 0.00% | flat |
| `passive-lp-kumbaya-2026-07-09-001` | kumbaya | `0x6bD9eeF2…` | ALLOW | 171.3d | 0.00% | stable/up |
| `spot-swap-base-2026-07-09-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 171.3d | 0.00% | flat |
| `spot-swap-base-2026-07-07-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 173.3d | 0.00% | flat |
| `spot-swap-base-2026-07-07-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 173.3d | 0.00% | flat |
| `passive-lp-kumbaya-2026-07-07-001` | kumbaya | `0x6bD9eeF2…` | ALLOW | 173.3d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-10-10-001` | kumbaya | `0x6bD9eeF2…` | WARN | 78.4d | 0.00% | stable/up |
| `spot-swap-base-2026-10-10-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 78.4d | 0.00% | stable/up |
| `spot-swap-base-2026-10-10-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 78.4d | 0.00% | stable/up |
| `spot-swap-base-2026-08-24-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 125.5d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-08-24-001` | kumbaya | `0x6bD9eeF2…` | WARN | 125.5d | 0.00% | stable/up |
| `spot-swap-base-2026-08-24-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 125.5d | 0.00% | stable/up |
| `spot-swap-base-2026-10-17-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 71.3d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-10-17-001` | kumbaya | `0x6bD9eeF2…` | WARN | 71.3d | 0.00% | stable/up |
| `spot-swap-base-2026-10-17-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 71.3d | 0.00% | stable/up |
| `spot-swap-base-2026-10-28-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 59.6d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-10-28-001` | kumbaya | `0x6bD9eeF2…` | WARN | 59.6d | 0.00% | stable/up |
| `spot-swap-base-2026-10-28-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 59.6d | 0.00% | stable/up |
| `spot-swap-base-2026-08-23-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 126.5d | -20.00% | unexitable (errored) |
| `spot-swap-base-2026-08-23-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 126.5d | -20.00% | unexitable (errored) |
| `passive-lp-kumbaya-2026-08-23-001` | kumbaya | `0x6bD9eeF2…` | WARN | 126.5d | -20.00% | unexitable (errored) |
| `spot-swap-base-2026-10-21-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 67d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-10-21-001` | kumbaya | `0x6bD9eeF2…` | WARN | 67d | 0.00% | stable/up |
| `spot-swap-base-2026-10-21-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 67d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-08-15-001` | kumbaya | `0x6bD9eeF2…` | WARN | 133.9d | 0.00% | stable/up |
| `spot-swap-base-2026-08-15-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 133.9d | 0.00% | stable/up |
| `spot-swap-base-2026-08-15-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 133.9d | 0.00% | stable/up |
| `spot-swap-base-2026-10-26-001` | uniswap-v3-base | `0x94bfc057…` | ERROR | 61.9d | 0.00% | flat |
| `spot-swap-base-2026-10-26-002` | uniswap-v3-base | `0x46880b40…` | ERROR | 61.9d | 0.00% | flat |
| `passive-lp-kumbaya-2026-10-26-001` | kumbaya | `0x6bD9eeF2…` | ERROR | 61.9d | -50.00% | LOSS (patch) |
| `spot-swap-base-2026-08-12-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 136.9d | -20.00% | unexitable (errored) |
| `passive-lp-kumbaya-2026-08-12-001` | kumbaya | `0x6bD9eeF2…` | WARN | 136.9d | 0.00% | stable/up |
| `spot-swap-base-2026-08-12-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 136.9d | 0.00% | stable/up |
| `spot-swap-base-2026-10-19-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 69d | -20.00% | unexitable (errored) |
| `spot-swap-base-2026-10-19-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 69d | -20.00% | unexitable (errored) |
| `passive-lp-kumbaya-2026-10-19-001` | kumbaya | `0x6bD9eeF2…` | WARN | 69d | -20.00% | unexitable (errored) |
| `passive-lp-kumbaya-2026-08-30-001` | kumbaya | `0x6bD9eeF2…` | WARN | 119.1d | 0.00% | stable/up |
| `spot-swap-base-2026-08-30-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 119.1d | 0.00% | stable/up |
| `spot-swap-base-2026-08-30-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 119.1d | 0.00% | stable/up |
| `spot-swap-base-2026-10-04-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 83.8d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-10-04-001` | kumbaya | `0x6bD9eeF2…` | WARN | 83.8d | 0.00% | stable/up |
| `spot-swap-base-2026-10-04-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 83.8d | 0.00% | stable/up |
| `spot-swap-base-2026-10-03-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 84.8d | 0.00% | stable/up |
| `spot-swap-base-2026-10-03-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 84.8d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-10-03-001` | kumbaya | `0x6bD9eeF2…` | WARN | 84.8d | 0.00% | stable/up |
| `spot-swap-base-2026-08-08-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 141d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-08-08-001` | kumbaya | `0x6bD9eeF2…` | WARN | 141d | 0.00% | stable/up |
| `spot-swap-base-2026-08-08-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 141d | 0.00% | stable/up |
| `spot-swap-base-2026-08-01-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 148.4d | -20.00% | unexitable (errored) |
| `passive-lp-kumbaya-2026-08-01-001` | kumbaya | `0x6bD9eeF2…` | WARN | 148.4d | -50.00% | LOSS (patch) |
| `spot-swap-base-2026-08-01-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 148.4d | -50.00% | LOSS (patch) |
| `spot-swap-base-2026-08-06-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 143.3d | 0.00% | stable/up |
| `spot-swap-base-2026-08-06-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 143.3d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-08-06-001` | kumbaya | `0x6bD9eeF2…` | WARN | 143.3d | 0.00% | stable/up |
| `spot-swap-base-2026-07-25-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 154.7d | 0.00% | flat |
| `passive-lp-kumbaya-2026-07-25-001` | kumbaya | `0x6bD9eeF2…` | ALLOW | 154.7d | -50.00% | LOSS (patch) |
| `spot-swap-base-2026-07-25-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 154.7d | 0.00% | flat |
| `spot-swap-base-2026-07-22-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 157.8d | 0.00% | flat |
| `spot-swap-base-2026-07-22-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 157.8d | 0.00% | flat |
| `passive-lp-kumbaya-2026-07-22-001` | kumbaya | `0x6bD9eeF2…` | ALLOW | 157.8d | -50.00% | LOSS (patch) |
| `passive-lp-kumbaya-2026-07-14-001` | kumbaya | `0x6bD9eeF2…` | ALLOW | 165.9d | 0.00% | stable/up |
| `spot-swap-base-2026-07-14-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 165.9d | 0.00% | flat |
| `spot-swap-base-2026-07-14-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 165.9d | 0.00% | flat |
| `spot-swap-base-2026-07-13-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 167.2d | 0.00% | flat |
| `passive-lp-kumbaya-2026-07-13-001` | kumbaya | `0x6bD9eeF2…` | ALLOW | 167.2d | 0.00% | stable/up |
| `spot-swap-base-2026-07-13-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 167.2d | 0.00% | flat |
| `spot-swap-base-2026-08-07-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 142d | 0.00% | stable/up |
| `spot-swap-base-2026-08-07-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 142d | 0.08% | stable/up |
| `passive-lp-kumbaya-2026-08-07-001` | kumbaya | `0x6bD9eeF2…` | WARN | 142d | 0.00% | stable/up |
| `spot-swap-base-2026-08-09-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 140d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-08-09-001` | kumbaya | `0x6bD9eeF2…` | WARN | 140d | 0.00% | stable/up |
| `spot-swap-base-2026-08-09-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 140d | 0.00% | stable/up |
| `spot-swap-base-2026-10-02-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 85.8d | -50.00% | LOSS (patch) |
| `spot-swap-base-2026-10-02-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 85.8d | -50.00% | LOSS (patch) |
| `passive-lp-kumbaya-2026-10-02-001` | kumbaya | `0x6bD9eeF2…` | WARN | 85.8d | -20.00% | unexitable (errored) |
| `passive-lp-kumbaya-2026-08-31-001` | kumbaya | `0x6bD9eeF2…` | WARN | 118.1d | 0.00% | stable/up |
| `spot-swap-base-2026-08-31-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 118.1d | 0.00% | stable/up |
| `spot-swap-base-2026-08-31-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 118.1d | 0.00% | stable/up |
| `spot-swap-base-2026-10-05-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 82.8d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-10-05-001` | kumbaya | `0x6bD9eeF2…` | WARN | 82.8d | 0.00% | stable/up |
| `spot-swap-base-2026-10-05-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 82.8d | 0.00% | stable/up |
| `spot-swap-base-2026-07-12-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 168.2d | 0.00% | flat |
| `passive-lp-kumbaya-2026-07-12-001` | kumbaya | `0x6bD9eeF2…` | ALLOW | 168.2d | 0.00% | stable/up |
| `spot-swap-base-2026-07-12-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 168.2d | 0.00% | flat |
| `passive-lp-kumbaya-2026-07-15-001` | kumbaya | `0x6bD9eeF2…` | ALLOW | 164.9d | 0.00% | stable/up |
| `spot-swap-base-2026-07-15-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 164.9d | 0.00% | flat |
| `spot-swap-base-2026-07-15-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 164.9d | 0.00% | flat |
| `spot-swap-base-2026-07-23-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 156.8d | 0.00% | flat |
| `spot-swap-base-2026-07-23-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 156.8d | 0.00% | flat |
| `passive-lp-kumbaya-2026-07-23-001` | kumbaya | `0x6bD9eeF2…` | ALLOW | 156.8d | -50.00% | LOSS (patch) |
| `spot-swap-base-2026-07-24-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 155.7d | 0.00% | flat |
| `passive-lp-kumbaya-2026-07-24-001` | kumbaya | `0x6bD9eeF2…` | ALLOW | 155.7d | -50.00% | LOSS (patch) |
| `spot-swap-base-2026-07-24-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 155.7d | 0.00% | flat |
| `passive-lp-kumbaya-2026-09-07-001` | kumbaya | `0x6bD9eeF2…` | WARN | 111d | 0.00% | stable/up |
| `spot-swap-base-2026-09-07-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 111d | 0.00% | stable/up |
| `spot-swap-base-2026-09-07-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 111d | 0.00% | stable/up |
| `spot-swap-base-2026-12-13-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 13.5d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-12-13-001` | kumbaya | `0x6bD9eeF2…` | WARN | 13.5d | 0.00% | stable/up |
| `spot-swap-base-2026-12-13-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 13.5d | 0.00% | stable/up |
| `spot-swap-base-2026-12-25-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 2.1d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-12-25-001` | kumbaya | `0x6bD9eeF2…` | WARN | 2.1d | 0.00% | flat |
| `spot-swap-base-2026-12-25-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 2.1d | 0.00% | flat |
| `spot-swap-base-2026-09-09-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 108.7d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-09-09-001` | kumbaya | `0x6bD9eeF2…` | WARN | 108.7d | 0.00% | stable/up |
| `spot-swap-base-2026-09-09-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 108.7d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-11-02-001` | kumbaya | `0x6bD9eeF2…` | WARN | 55.2d | -20.00% | unexitable (errored) |
| `spot-swap-base-2026-11-02-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 55.2d | 0.00% | stable/up |
| `spot-swap-base-2026-11-02-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 55.2d | 0.00% | stable/up |
| `spot-swap-base-2026-11-05-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 52.1d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-11-05-001` | kumbaya | `0x6bD9eeF2…` | WARN | 52.1d | 0.00% | stable/up |
| `spot-swap-base-2026-11-05-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 52.1d | 0.00% | stable/up |
| `spot-swap-base-2026-12-22-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 5.1d | 0.00% | stable/up |
| `spot-swap-base-2026-12-22-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 5.1d | 0.00% | flat |
| `passive-lp-kumbaya-2026-12-22-001` | kumbaya | `0x6bD9eeF2…` | WARN | 5.1d | 0.00% | flat |
| `spot-swap-base-2026-06-12-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 197.7d | 0.00% | flat |
| `passive-lp-kumbaya-2026-06-12-001` | kumbaya | `0x6bD9eeF2…` | ALLOW | 197.7d | 0.00% | stable/up |
| `spot-swap-base-2026-06-12-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 197.7d | 0.00% | flat |
| `spot-swap-base-2026-06-15-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 195.6d | 0.00% | flat |
| `spot-swap-base-2026-06-15-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 195.6d | 0.00% | flat |
| `passive-lp-kumbaya-2026-06-15-001` | kumbaya | `0x6bD9eeF2…` | ALLOW | 195.6d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-06-23-001` | kumbaya | `0x6bD9eeF2…` | ALLOW | 187.2d | 0.00% | stable/up |
| `spot-swap-base-2026-06-23-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 187.2d | -20.00% | unexitable (errored) |
| `spot-swap-base-2026-06-23-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 187.2d | -20.00% | unexitable (errored) |
| `spot-swap-base-2026-06-24-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 186.2d | -50.00% | LOSS (patch) |
| `passive-lp-kumbaya-2026-06-24-001` | kumbaya | `0x6bD9eeF2…` | ALLOW | 186.2d | -50.00% | LOSS (patch) |
| `spot-swap-base-2026-06-24-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 186.2d | -50.00% | LOSS (patch) |
| `spot-swap-base-2026-09-30-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 87.8d | 0.00% | stable/up |
| `spot-swap-base-2026-09-30-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 87.8d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-09-30-001` | kumbaya | `0x6bD9eeF2…` | WARN | 87.8d | 0.00% | stable/up |
| `spot-swap-base-2026-12-23-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 4.1d | 0.00% | stable/up |
| `spot-swap-base-2026-12-23-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 4.1d | 0.00% | flat |
| `passive-lp-kumbaya-2026-12-23-001` | kumbaya | `0x6bD9eeF2…` | WARN | 4.1d | 0.00% | flat |
| `spot-swap-base-2026-11-04-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 53.1d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-11-04-001` | kumbaya | `0x6bD9eeF2…` | WARN | 53.1d | 0.00% | stable/up |
| `spot-swap-base-2026-11-04-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 53.1d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-11-03-001` | kumbaya | `0x6bD9eeF2…` | WARN | 54.2d | -20.00% | unexitable (errored) |
| `spot-swap-base-2026-11-03-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 54.2d | 0.00% | stable/up |
| `spot-swap-base-2026-11-03-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 54.2d | 0.00% | stable/up |
| `spot-swap-base-2026-12-24-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 3.1d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-12-24-001` | kumbaya | `0x6bD9eeF2…` | WARN | 3.1d | 0.00% | flat |
| `spot-swap-base-2026-12-24-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 3.1d | 0.00% | flat |
| `spot-swap-base-2026-09-08-001` | uniswap-v3-base | `0x94bfc057…` | ERROR | 110d | 0.00% | flat |
| `passive-lp-kumbaya-2026-09-08-001` | kumbaya | `0x6bD9eeF2…` | ERROR | 110d | -50.00% | LOSS (patch) |
| `spot-swap-base-2026-09-08-002` | uniswap-v3-base | `0x46880b40…` | ERROR | 110d | 0.00% | flat |
| `spot-swap-base-2026-09-01-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 117.1d | -20.00% | unexitable (errored) |
| `passive-lp-kumbaya-2026-09-01-001` | kumbaya | `0x6bD9eeF2…` | WARN | 117.1d | -20.00% | unexitable (errored) |
| `spot-swap-base-2026-09-01-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 117.1d | -20.00% | unexitable (errored) |
| `spot-swap-base-2026-12-12-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 14.6d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-12-12-001` | kumbaya | `0x6bD9eeF2…` | WARN | 14.6d | 0.00% | stable/up |
| `spot-swap-base-2026-12-12-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 14.6d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-09-06-001` | kumbaya | `0x6bD9eeF2…` | WARN | 112d | 0.00% | stable/up |
| `spot-swap-base-2026-09-06-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 112d | 0.00% | stable/up |
| `spot-swap-base-2026-09-06-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 112d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-12-15-001` | kumbaya | `0x6bD9eeF2…` | WARN | 12.5d | 0.00% | stable/up |
| `spot-swap-base-2026-12-15-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 12.5d | 0.00% | stable/up |
| `spot-swap-base-2026-12-15-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 12.5d | 0.00% | stable/up |
| `spot-swap-base-2026-06-25-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 185.2d | -50.00% | LOSS (patch) |
| `passive-lp-kumbaya-2026-06-25-001` | kumbaya | `0x6bD9eeF2…` | ALLOW | 185.2d | -50.00% | LOSS (patch) |
| `spot-swap-base-2026-06-25-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 185.2d | -50.00% | LOSS (patch) |
| `passive-lp-kumbaya-2026-06-22-001` | kumbaya | `0x6bD9eeF2…` | ALLOW | 188.2d | 0.00% | stable/up |
| `spot-swap-base-2026-06-22-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 188.2d | 0.00% | flat |
| `spot-swap-base-2026-06-22-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 188.2d | 0.00% | flat |
| `spot-swap-base-2026-06-14-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 196.6d | 0.00% | flat |
| `spot-swap-base-2026-06-14-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 196.6d | 0.00% | flat |
| `passive-lp-kumbaya-2026-06-14-001` | kumbaya | `0x6bD9eeF2…` | ALLOW | 196.6d | 0.00% | stable/up |
| `spot-swap-base-2026-11-14-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 42.7d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-11-14-001` | kumbaya | `0x6bD9eeF2…` | WARN | 42.7d | 0.00% | stable/up |
| `spot-swap-base-2026-11-14-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 42.7d | 0.00% | stable/up |
| `spot-swap-base-2026-09-20-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 98.3d | 0.00% | stable/up |
| `spot-swap-base-2026-09-20-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 98.3d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-09-20-001` | kumbaya | `0x6bD9eeF2…` | WARN | 98.3d | 0.00% | stable/up |
| `spot-swap-base-2026-09-18-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 100.6d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-09-18-001` | kumbaya | `0x6bD9eeF2…` | WARN | 100.6d | 0.00% | stable/up |
| `spot-swap-base-2026-09-18-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 100.6d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-11-13-001` | kumbaya | `0x6bD9eeF2…` | WARN | 43.7d | 0.00% | stable/up |
| `spot-swap-base-2026-11-13-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 43.7d | 0.00% | stable/up |
| `spot-swap-base-2026-11-13-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 43.7d | 0.00% | stable/up |
| `spot-swap-base-2026-09-27-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 91.2d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-09-27-001` | kumbaya | `0x6bD9eeF2…` | WARN | 91.2d | 0.00% | stable/up |
| `spot-swap-base-2026-09-27-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 91.2d | 0.00% | stable/up |
| `spot-swap-base-2026-12-02-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 24.6d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-12-02-001` | kumbaya | `0x6bD9eeF2…` | WARN | 24.6d | 0.00% | stable/up |
| `spot-swap-base-2026-12-02-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 24.6d | 0.00% | stable/up |
| `spot-swap-base-2026-09-11-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 106.7d | -20.00% | unexitable (errored) |
| `passive-lp-kumbaya-2026-09-11-001` | kumbaya | `0x6bD9eeF2…` | WARN | 106.7d | -20.00% | unexitable (errored) |
| `spot-swap-base-2026-09-11-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 106.7d | -20.00% | unexitable (errored) |
| `spot-swap-base-2026-11-22-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 34.8d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-11-22-001` | kumbaya | `0x6bD9eeF2…` | WARN | 34.8d | 0.00% | stable/up |
| `spot-swap-base-2026-11-22-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 34.8d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-09-29-001` | kumbaya | `0x6bD9eeF2…` | WARN | 88.9d | 0.00% | stable/up |
| `spot-swap-base-2026-09-29-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 88.9d | 0.00% | stable/up |
| `spot-swap-base-2026-09-29-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 88.9d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-12-05-001` | kumbaya | `0x6bD9eeF2…` | WARN | 22d | 0.00% | stable/up |
| `spot-swap-base-2026-12-05-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 22d | 0.00% | stable/up |
| `spot-swap-base-2026-12-05-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 22d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-09-16-001` | kumbaya | `0x6bD9eeF2…` | WARN | 102.6d | 0.00% | stable/up |
| `spot-swap-base-2026-09-16-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 102.6d | 0.00% | stable/up |
| `spot-swap-base-2026-09-16-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 102.6d | 0.00% | stable/up |
| `spot-swap-base-2026-06-04-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 206.4d | 0.00% | stable/up |
| `spot-swap-base-2026-06-04-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 206.4d | -0.05% | TVL drift down |
| `passive-lp-kumbaya-2026-06-04-001` | kumbaya | `0x6bD9eeF2…` | ALLOW | 206.4d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-05-23-001` | kumbaya | `0x6bD9eeF2…` | ALLOW | 217.6d | 0.00% | stable/up |
| `spot-swap-base-2026-06-03-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 207.4d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-06-03-001` | kumbaya | `0x6bD9eeF2…` | ALLOW | 207.4d | 0.00% | stable/up |
| `spot-swap-base-2026-06-03-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 207.4d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-09-28-001` | kumbaya | `0x6bD9eeF2…` | WARN | 90.1d | 0.00% | stable/up |
| `spot-swap-base-2026-09-28-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 90.1d | 0.00% | stable/up |
| `spot-swap-base-2026-09-28-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 90.1d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-12-04-001` | kumbaya | `0x6bD9eeF2…` | WARN | 23d | -20.00% | unexitable (errored) |
| `spot-swap-base-2026-12-04-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 23d | 0.00% | stable/up |
| `spot-swap-base-2026-12-04-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 23d | -20.00% | unexitable (errored) |
| `spot-swap-base-2026-11-23-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 33.7d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-11-23-001` | kumbaya | `0x6bD9eeF2…` | WARN | 33.7d | 0.00% | stable/up |
| `spot-swap-base-2026-11-23-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 33.7d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-09-17-001` | kumbaya | `0x6bD9eeF2…` | WARN | 101.6d | 0.00% | stable/up |
| `spot-swap-base-2026-09-17-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 101.6d | 0.00% | stable/up |
| `spot-swap-base-2026-09-17-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 101.6d | 0.00% | stable/up |
| `spot-swap-base-2026-11-24-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 32.7d | 0.00% | stable/up |
| `spot-swap-base-2026-11-24-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 32.7d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-11-24-001` | kumbaya | `0x6bD9eeF2…` | WARN | 32.7d | 0.00% | stable/up |
| `spot-swap-base-2026-12-03-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 23.6d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-12-03-001` | kumbaya | `0x6bD9eeF2…` | WARN | 23.6d | 0.00% | stable/up |
| `spot-swap-base-2026-12-03-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 23.6d | 0.00% | stable/up |
| `spot-swap-base-2026-09-10-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 107.7d | 0.18% | stable/up |
| `passive-lp-kumbaya-2026-09-10-001` | kumbaya | `0x6bD9eeF2…` | WARN | 107.7d | 0.00% | stable/up |
| `spot-swap-base-2026-09-10-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 107.7d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-11-12-001` | kumbaya | `0x6bD9eeF2…` | WARN | 44.7d | 0.00% | stable/up |
| `spot-swap-base-2026-11-12-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 44.7d | 0.00% | stable/up |
| `spot-swap-base-2026-11-12-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 44.7d | 0.00% | stable/up |
| `spot-swap-base-2026-09-19-001` | uniswap-v3-base | `0x94bfc057…` | ERROR | 99.5d | 0.00% | flat |
| `passive-lp-kumbaya-2026-09-19-001` | kumbaya | `0x6bD9eeF2…` | ERROR | 99.5d | -50.00% | LOSS (patch) |
| `spot-swap-base-2026-09-19-002` | uniswap-v3-base | `0x46880b40…` | ERROR | 99.5d | 0.00% | flat |
| `spot-swap-base-2026-09-26-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 92.2d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-09-26-001` | kumbaya | `0x6bD9eeF2…` | WARN | 92.2d | 0.00% | stable/up |
| `spot-swap-base-2026-09-26-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 92.2d | -0.02% | TVL drift down |
| `spot-swap-base-2026-11-15-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 41.7d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-11-15-001` | kumbaya | `0x6bD9eeF2…` | WARN | 41.7d | 0.00% | stable/up |
| `spot-swap-base-2026-11-15-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 41.7d | 0.00% | stable/up |
| `spot-swap-base-2026-09-21-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 97.3d | 0.00% | stable/up |
| `spot-swap-base-2026-09-21-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 97.3d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-09-21-001` | kumbaya | `0x6bD9eeF2…` | WARN | 97.3d | 0.00% | stable/up |
| `spot-swap-base-2026-06-02-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 208.4d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-06-02-001` | kumbaya | `0x6bD9eeF2…` | ALLOW | 208.4d | 0.00% | stable/up |
| `spot-swap-base-2026-06-02-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 208.4d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-05-25-001` | kumbaya | `0x6bD9eeF2…` | ALLOW | 216.6d | 0.00% | stable/up |
| `spot-swap-base-2026-05-25-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 216.3d | 0.00% | stable/up |
| `spot-swap-base-2026-05-25-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 216.3d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-05-22-001` | kumbaya | `0x6bD9eeF2…` | ALLOW | 218.6d | 0.00% | stable/up |
| `spot-swap-base-2026-06-05-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 205.4d | 0.00% | stable/up |
| `spot-swap-base-2026-06-05-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 205.4d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-06-05-001` | kumbaya | `0x6bD9eeF2…` | ALLOW | 205.4d | 0.00% | stable/up |
| `spot-swap-base-2026-08-28-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 121.4d | 0.00% | stable/up |
| `spot-swap-base-2026-08-28-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 121.4d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-08-28-001` | kumbaya | `0x6bD9eeF2…` | WARN | 121.4d | 0.00% | stable/up |
| `spot-swap-base-2026-10-23-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 64.9d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-10-23-001` | kumbaya | `0x6bD9eeF2…` | WARN | 64.9d | 0.00% | stable/up |
| `spot-swap-base-2026-10-23-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 64.9d | 0.00% | stable/up |
| `spot-swap-base-2026-08-17-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 131.8d | 0.00% | stable/up |
| `spot-swap-base-2026-08-17-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 131.8d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-08-17-001` | kumbaya | `0x6bD9eeF2…` | WARN | 131.8d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-10-24-001` | kumbaya | `0x6bD9eeF2…` | WARN | 63.9d | 0.00% | stable/up |
| `spot-swap-base-2026-10-24-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 63.9d | 0.00% | stable/up |
| `spot-swap-base-2026-10-24-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 63.9d | 0.00% | stable/up |
| `spot-swap-base-2026-08-10-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 139d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-08-10-001` | kumbaya | `0x6bD9eeF2…` | WARN | 139d | 0.00% | stable/up |
| `spot-swap-base-2026-08-10-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 139d | 0.00% | stable/up |
| `spot-swap-base-2026-10-12-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 76.4d | 0.00% | stable/up |
| `spot-swap-base-2026-10-12-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 76.4d | -0.06% | TVL drift down |
| `passive-lp-kumbaya-2026-10-12-001` | kumbaya | `0x6bD9eeF2…` | WARN | 76.4d | 0.00% | stable/up |
| `spot-swap-base-2026-08-19-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 129.6d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-08-19-001` | kumbaya | `0x6bD9eeF2…` | WARN | 129.6d | 0.00% | stable/up |
| `spot-swap-base-2026-08-19-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 129.6d | 0.00% | stable/up |
| `spot-swap-base-2026-08-26-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 123.5d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-08-26-001` | kumbaya | `0x6bD9eeF2…` | WARN | 123.5d | 0.00% | stable/up |
| `spot-swap-base-2026-08-26-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 123.5d | 0.00% | stable/up |
| `spot-swap-base-2026-10-15-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 73.3d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-10-15-001` | kumbaya | `0x6bD9eeF2…` | WARN | 73.3d | 0.00% | stable/up |
| `spot-swap-base-2026-10-15-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 73.3d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-07-05-001` | kumbaya | `0x6bD9eeF2…` | ALLOW | 175.3d | 0.00% | stable/up |
| `spot-swap-base-2026-07-05-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 175.3d | 0.00% | flat |
| `spot-swap-base-2026-07-05-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 175.3d | 0.00% | flat |
| `spot-swap-base-2026-10-14-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 74.4d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-10-14-001` | kumbaya | `0x6bD9eeF2…` | WARN | 74.4d | 0.00% | stable/up |
| `spot-swap-base-2026-10-14-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 74.4d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-08-20-001` | kumbaya | `0x6bD9eeF2…` | WARN | 128.5d | 0.00% | stable/up |
| `spot-swap-base-2026-08-20-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 128.5d | 0.00% | stable/up |
| `spot-swap-base-2026-08-20-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 128.5d | 0.00% | stable/up |
| `spot-swap-base-2026-08-18-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 130.6d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-08-18-001` | kumbaya | `0x6bD9eeF2…` | WARN | 130.6d | 0.00% | stable/up |
| `spot-swap-base-2026-08-18-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 130.6d | 0.00% | stable/up |
| `spot-swap-base-2026-10-13-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 75.4d | 0.00% | stable/up |
| `spot-swap-base-2026-10-13-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 75.4d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-10-13-001` | kumbaya | `0x6bD9eeF2…` | WARN | 75.4d | 0.00% | stable/up |
| `spot-swap-base-2026-08-27-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 122.4d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-08-27-001` | kumbaya | `0x6bD9eeF2…` | WARN | 122.4d | 0.00% | stable/up |
| `spot-swap-base-2026-08-27-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 122.4d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-10-25-001` | kumbaya | `0x6bD9eeF2…` | WARN | 62.9d | 0.00% | stable/up |
| `spot-swap-base-2026-10-25-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 62.9d | 0.00% | stable/up |
| `spot-swap-base-2026-10-25-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 62.9d | 0.00% | stable/up |
| `spot-swap-base-2026-08-11-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 137.9d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-08-11-001` | kumbaya | `0x6bD9eeF2…` | WARN | 137.9d | 0.00% | stable/up |
| `spot-swap-base-2026-08-11-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 137.9d | -20.00% | unexitable (errored) |
| `spot-swap-base-2026-10-22-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 65.9d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-10-22-001` | kumbaya | `0x6bD9eeF2…` | WARN | 65.9d | -20.00% | unexitable (errored) |
| `spot-swap-base-2026-10-22-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 65.9d | 0.00% | stable/up |
| `spot-swap-base-2026-08-29-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 120.4d | 0.00% | stable/up |
| `spot-swap-base-2026-08-29-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 120.4d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-08-29-001` | kumbaya | `0x6bD9eeF2…` | WARN | 120.4d | 0.00% | stable/up |
| `spot-swap-base-2026-08-16-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 132.9d | 0.00% | stable/up |
| `spot-swap-base-2026-08-16-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 132.9d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-08-16-001` | kumbaya | `0x6bD9eeF2…` | WARN | 132.9d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-07-04-001` | kumbaya | `0x6bD9eeF2…` | ALLOW | 176.4d | 0.00% | stable/up |
| `spot-swap-base-2026-07-04-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 176.4d | 0.00% | flat |
| `spot-swap-base-2026-07-04-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 176.4d | 0.00% | flat |
| `spot-swap-base-2026-07-03-002` | uniswap-v3-base | `0x46880b40…` | ERROR | 177.4d | 0.00% | flat |
| `passive-lp-kumbaya-2026-07-03-001` | kumbaya | `0x6bD9eeF2…` | ERROR | 177.4d | 0.00% | flat |
| `spot-swap-base-2026-07-03-001` | uniswap-v3-base | `0x94bfc057…` | ERROR | 177.4d | 0.00% | flat |
| `passive-lp-kumbaya-2026-07-21-001` | kumbaya | `0x6bD9eeF2…` | ALLOW | 158.8d | -50.00% | LOSS (patch) |
| `spot-swap-base-2026-07-21-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 158.8d | 0.00% | flat |
| `spot-swap-base-2026-07-21-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 158.8d | 0.00% | flat |
| `spot-swap-base-2026-07-19-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 160.8d | 0.00% | flat |
| `passive-lp-kumbaya-2026-07-19-001` | kumbaya | `0x6bD9eeF2…` | ALLOW | 160.8d | 0.00% | stable/up |
| `spot-swap-base-2026-07-19-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 160.8d | 0.00% | flat |
| `spot-swap-base-2026-07-10-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 170.2d | 0.00% | flat |
| `passive-lp-kumbaya-2026-07-10-001` | kumbaya | `0x6bD9eeF2…` | ALLOW | 170.2d | 0.00% | stable/up |
| `spot-swap-base-2026-07-10-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 170.2d | 0.00% | flat |
| `spot-swap-base-2026-07-17-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 162.9d | 0.00% | flat |
| `spot-swap-base-2026-07-17-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 162.9d | 0.00% | flat |
| `passive-lp-kumbaya-2026-07-17-001` | kumbaya | `0x6bD9eeF2…` | ALLOW | 162.9d | 0.00% | stable/up |
| `spot-swap-base-2026-07-28-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 152.4d | 0.00% | flat |
| `spot-swap-base-2026-07-28-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 152.4d | 0.00% | flat |
| `passive-lp-kumbaya-2026-07-28-001` | kumbaya | `0x6bD9eeF2…` | ALLOW | 152.4d | -50.00% | LOSS (patch) |
| `spot-swap-base-2026-10-07-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 80.7d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-10-07-001` | kumbaya | `0x6bD9eeF2…` | WARN | 80.7d | 0.00% | stable/up |
| `spot-swap-base-2026-10-07-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 80.7d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-08-05-001` | kumbaya | `0x6bD9eeF2…` | WARN | 144.3d | 0.00% | stable/up |
| `spot-swap-base-2026-08-05-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 144.3d | 0.00% | stable/up |
| `spot-swap-base-2026-08-05-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 144.3d | 0.00% | stable/up |
| `spot-swap-base-2026-10-31-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 57.5d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-10-31-001` | kumbaya | `0x6bD9eeF2…` | ERROR | 57.5d | -50.00% | LOSS (patch) |
| `spot-swap-base-2026-10-31-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 57.5d | 0.00% | stable/up |
| `spot-swap-base-2026-10-09-001` | uniswap-v3-base | `0x94bfc057…` | ERROR | 79.7d | 0.00% | flat |
| `spot-swap-base-2026-10-09-002` | uniswap-v3-base | `0x46880b40…` | ERROR | 79.7d | 0.00% | flat |
| `passive-lp-kumbaya-2026-10-09-001` | kumbaya | `0x6bD9eeF2…` | ERROR | 79.7d | -50.00% | LOSS (patch) |
| `spot-swap-base-2026-08-02-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 147.4d | 0.00% | flat |
| `passive-lp-kumbaya-2026-08-02-001` | kumbaya | `0x6bD9eeF2…` | WARN | 147.4d | 0.00% | stable/up |
| `spot-swap-base-2026-08-02-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 147.4d | 0.00% | flat |
| `spot-swap-base-2026-07-16-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 163.9d | 0.00% | flat |
| `spot-swap-base-2026-07-16-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 163.9d | 0.00% | flat |
| `passive-lp-kumbaya-2026-07-16-001` | kumbaya | `0x6bD9eeF2…` | ALLOW | 163.9d | 0.00% | stable/up |
| `spot-swap-base-2026-07-29-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 151.4d | 0.00% | flat |
| `spot-swap-base-2026-07-29-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 151.4d | 0.00% | flat |
| `passive-lp-kumbaya-2026-07-29-001` | kumbaya | `0x6bD9eeF2…` | WARN | 151.4d | 0.00% | stable/up |
| `spot-swap-base-2026-07-11-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 169.2d | 0.00% | flat |
| `passive-lp-kumbaya-2026-07-11-001` | kumbaya | `0x6bD9eeF2…` | ALLOW | 169.2d | 0.00% | stable/up |
| `spot-swap-base-2026-07-11-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 169.2d | 0.00% | flat |
| `spot-swap-base-2026-07-27-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 153.5d | 0.00% | flat |
| `passive-lp-kumbaya-2026-07-27-001` | kumbaya | `0x6bD9eeF2…` | ALLOW | 153.5d | -50.00% | LOSS (patch) |
| `spot-swap-base-2026-07-27-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 153.5d | 0.00% | flat |
| `spot-swap-base-2026-07-18-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 161.9d | 0.00% | flat |
| `passive-lp-kumbaya-2026-07-18-001` | kumbaya | `0x6bD9eeF2…` | ALLOW | 161.9d | 0.00% | stable/up |
| `spot-swap-base-2026-07-18-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 161.9d | 0.00% | flat |
| `passive-lp-kumbaya-2026-07-20-001` | kumbaya | `0x6bD9eeF2…` | ALLOW | 159.8d | 0.00% | stable/up |
| `spot-swap-base-2026-07-20-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 159.8d | -20.00% | unexitable (errored) |
| `spot-swap-base-2026-07-20-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 159.8d | -20.00% | unexitable (errored) |
| `spot-swap-base-2026-08-03-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 146.3d | 0.00% | flat |
| `passive-lp-kumbaya-2026-08-03-001` | kumbaya | `0x6bD9eeF2…` | WARN | 146.3d | 0.00% | stable/up |
| `spot-swap-base-2026-08-03-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 146.3d | 0.00% | flat |
| `passive-lp-kumbaya-2026-08-04-001` | kumbaya | `0x6bD9eeF2…` | WARN | 145.3d | 0.00% | stable/up |
| `spot-swap-base-2026-08-04-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 145.3d | 0.00% | stable/up |
| `spot-swap-base-2026-08-04-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 145.3d | 0.00% | stable/up |
| `spot-swap-base-2026-10-30-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 58.5d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-10-30-001` | kumbaya | `0x6bD9eeF2…` | WARN | 58.5d | 0.00% | stable/up |
| `spot-swap-base-2026-10-30-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 58.5d | -0.47% | TVL drift down |
| `spot-swap-base-2026-10-06-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 81.7d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-10-06-001` | kumbaya | `0x6bD9eeF2…` | WARN | 81.7d | 0.00% | stable/up |
| `spot-swap-base-2026-10-06-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 81.7d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-10-01-001` | kumbaya | `0x6bD9eeF2…` | WARN | 86.8d | -20.00% | unexitable (errored) |
| `spot-swap-base-2026-10-01-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 86.8d | -20.00% | unexitable (errored) |
| `spot-swap-base-2026-10-01-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 86.8d | -20.00% | unexitable (errored) |
| `passive-lp-kumbaya-2026-06-16-001` | kumbaya | `0x6bD9eeF2…` | ALLOW | 194.6d | 0.00% | stable/up |
| `spot-swap-base-2026-06-16-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 194.6d | 0.00% | flat |
| `spot-swap-base-2026-06-16-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 194.6d | 0.00% | flat |
| `spot-swap-base-2026-05-31-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 210.5d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-05-31-001` | kumbaya | `0x6bD9eeF2…` | ALLOW | 210.5d | 0.00% | stable/up |
| `spot-swap-base-2026-05-31-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 210.5d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-06-29-001` | kumbaya | `0x6bD9eeF2…` | ALLOW | 181.1d | 0.00% | stable/up |
| `spot-swap-base-2026-06-29-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 181.1d | 0.00% | flat |
| `spot-swap-base-2026-06-29-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 181.1d | 0.00% | flat |
| `spot-swap-base-2026-06-11-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 198.7d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-06-11-001` | kumbaya | `0x6bD9eeF2…` | ALLOW | 198.7d | 0.00% | stable/up |
| `spot-swap-base-2026-06-11-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 198.7d | 0.00% | stable/up |
| `spot-swap-base-2026-06-27-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 183.2d | 0.00% | flat |
| `passive-lp-kumbaya-2026-06-27-001` | kumbaya | `0x6bD9eeF2…` | ALLOW | 183.2d | 0.00% | stable/up |
| `spot-swap-base-2026-06-27-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 183.2d | 0.00% | flat |
| `spot-swap-base-2026-06-18-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 192.3d | 0.00% | flat |
| `passive-lp-kumbaya-2026-06-18-001` | kumbaya | `0x6bD9eeF2…` | ALLOW | 192.3d | 0.00% | stable/up |
| `spot-swap-base-2026-06-18-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 192.3d | 0.00% | flat |
| `spot-swap-base-2026-06-20-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 190.3d | 0.00% | flat |
| `spot-swap-base-2026-06-20-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 190.3d | 0.00% | flat |
| `passive-lp-kumbaya-2026-06-20-001` | kumbaya | `0x6bD9eeF2…` | ALLOW | 190.3d | 0.00% | stable/up |
| `spot-swap-base-2026-09-03-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 115.1d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-09-03-001` | kumbaya | `0x6bD9eeF2…` | WARN | 115.1d | 0.00% | stable/up |
| `spot-swap-base-2026-09-03-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 115.1d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-11-08-001` | kumbaya | `0x6bD9eeF2…` | WARN | 49.1d | 0.00% | stable/up |
| `spot-swap-base-2026-11-08-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 49.1d | 0.00% | stable/up |
| `spot-swap-base-2026-11-08-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 49.1d | 0.00% | stable/up |
| `spot-swap-base-2026-12-10-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 16.9d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-12-10-001` | kumbaya | `0x6bD9eeF2…` | WARN | 16.9d | 0.00% | stable/up |
| `spot-swap-base-2026-12-10-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 16.9d | 0.00% | stable/up |
| `spot-swap-base-2026-09-04-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 114d | 0.00% | stable/up |
| `spot-swap-base-2026-09-04-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 114d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-09-04-001` | kumbaya | `0x6bD9eeF2…` | WARN | 114d | 0.00% | stable/up |
| `spot-swap-base-2026-11-30-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 26.9d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-11-30-001` | kumbaya | `0x6bD9eeF2…` | WARN | 26.9d | 0.00% | stable/up |
| `spot-swap-base-2026-11-30-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 26.9d | 0.00% | stable/up |
| `spot-swap-base-2026-12-17-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 10.5d | 0.00% | stable/up |
| `spot-swap-base-2026-12-17-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 10.5d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-12-17-001` | kumbaya | `0x6bD9eeF2…` | WARN | 10.5d | 0.00% | stable/up |
| `spot-swap-base-2026-11-06-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 51.1d | 5.87% | stable/up |
| `passive-lp-kumbaya-2026-11-06-001` | kumbaya | `0x6bD9eeF2…` | WARN | 51.1d | 0.00% | stable/up |
| `spot-swap-base-2026-11-06-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 51.1d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-12-21-001` | kumbaya | `0x6bD9eeF2…` | WARN | 6.2d | 0.00% | flat |
| `spot-swap-base-2026-12-21-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 6.2d | 0.00% | flat |
| `spot-swap-base-2026-12-21-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 6.2d | 0.00% | stable/up |
| `spot-swap-base-2026-12-19-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 8.2d | -20.00% | unexitable (errored) |
| `passive-lp-kumbaya-2026-12-19-001` | kumbaya | `0x6bD9eeF2…` | WARN | 8.2d | -20.00% | unexitable (errored) |
| `spot-swap-base-2026-12-19-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 8.2d | -20.00% | unexitable (errored) |
| `spot-swap-base-2026-12-26-002` | uniswap-v3-base | `0x46880b40…` | ERROR | 1.1d | 0.00% | flat |
| `passive-lp-kumbaya-2026-12-26-001` | kumbaya | `0x6bD9eeF2…` | ERROR | 1.1d | 0.00% | flat |
| `spot-swap-base-2026-12-26-001` | uniswap-v3-base | `0x94bfc057…` | ERROR | 1.1d | 0.00% | flat |
| `spot-swap-base-2026-11-01-001` | uniswap-v3-base | `0x94bfc057…` | ERROR | 56.4d | 0.00% | flat |
| `spot-swap-base-2026-11-01-002` | uniswap-v3-base | `0x46880b40…` | ERROR | 56.4d | 0.00% | flat |
| `passive-lp-kumbaya-2026-11-01-001` | kumbaya | `0x6bD9eeF2…` | ERROR | 56.4d | -50.00% | LOSS (patch) |
| `spot-swap-base-2026-06-21-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 189.3d | 0.00% | flat |
| `spot-swap-base-2026-06-21-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 189.3d | 0.00% | flat |
| `passive-lp-kumbaya-2026-06-21-001` | kumbaya | `0x6bD9eeF2…` | ALLOW | 189.3d | 0.00% | stable/up |
| `spot-swap-base-2026-06-26-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 184.2d | 0.00% | flat |
| `passive-lp-kumbaya-2026-06-26-001` | kumbaya | `0x6bD9eeF2…` | ALLOW | 184.2d | 0.00% | stable/up |
| `spot-swap-base-2026-06-26-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 184.2d | 0.00% | flat |
| `spot-swap-base-2026-06-19-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 191.3d | 0.00% | flat |
| `passive-lp-kumbaya-2026-06-19-001` | kumbaya | `0x6bD9eeF2…` | ALLOW | 191.3d | 0.00% | stable/up |
| `spot-swap-base-2026-06-19-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 191.3d | 0.00% | flat |
| `spot-swap-base-2026-06-10-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 199.7d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-06-10-001` | kumbaya | `0x6bD9eeF2…` | ALLOW | 199.7d | -50.00% | LOSS (patch) |
| `spot-swap-base-2026-06-10-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 199.7d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-05-08-001` | kumbaya | `0x6bD9eeF2…` | ALLOW | 232d | -0.99% | TVL drift down |
| `spot-swap-base-2026-05-30-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 211.5d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-05-30-001` | kumbaya | `0x6bD9eeF2…` | ALLOW | 211.5d | 0.00% | stable/up |
| `spot-swap-base-2026-05-30-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 211.5d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-06-17-001` | kumbaya | `0x6bD9eeF2…` | ALLOW | 193.6d | 0.00% | stable/up |
| `spot-swap-base-2026-06-17-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 193.6d | 0.00% | flat |
| `spot-swap-base-2026-06-17-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 193.6d | 0.00% | flat |
| `passive-lp-kumbaya-2026-06-28-001` | kumbaya | `0x6bD9eeF2…` | ALLOW | 182.1d | 0.00% | stable/up |
| `spot-swap-base-2026-06-28-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 182.1d | 0.00% | flat |
| `spot-swap-base-2026-06-28-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 182.1d | 0.00% | flat |
| `spot-swap-base-2026-12-18-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 9.5d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-12-18-001` | kumbaya | `0x6bD9eeF2…` | WARN | 9.5d | 0.00% | stable/up |
| `spot-swap-base-2026-12-18-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 9.5d | 0.00% | stable/up |
| `spot-swap-base-2026-12-27-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 219.4d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-12-27-001` | kumbaya | `0x6bD9eeF2…` | ALLOW | 233d | 0.04% | stable/up |
| `spot-swap-base-2026-12-27-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 219.4d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-12-20-001` | kumbaya | `0x6bD9eeF2…` | WARN | 7.2d | -20.00% | unexitable (errored) |
| `spot-swap-base-2026-12-20-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 7.2d | -20.00% | unexitable (errored) |
| `spot-swap-base-2026-12-20-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 7.2d | 0.00% | stable/up |
| `spot-swap-base-2026-11-07-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 50.1d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-11-07-001` | kumbaya | `0x6bD9eeF2…` | WARN | 50.1d | 0.00% | stable/up |
| `spot-swap-base-2026-11-07-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 50.1d | 0.00% | stable/up |
| `spot-swap-base-2026-09-05-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 113d | 85.71% | stable/up |
| `spot-swap-base-2026-09-05-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 113d | -4.98% | TVL drift down |
| `passive-lp-kumbaya-2026-09-05-001` | kumbaya | `0x6bD9eeF2…` | WARN | 113d | 0.00% | stable/up |
| `spot-swap-base-2026-12-16-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 11.5d | 0.00% | stable/up |
| `spot-swap-base-2026-12-16-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 11.5d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-12-16-001` | kumbaya | `0x6bD9eeF2…` | WARN | 11.5d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-11-09-001` | kumbaya | `0x6bD9eeF2…` | WARN | 47.8d | 0.00% | stable/up |
| `spot-swap-base-2026-11-09-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 47.8d | 0.00% | stable/up |
| `spot-swap-base-2026-11-09-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 47.8d | 0.00% | stable/up |
| `spot-swap-base-2026-09-02-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 116.1d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-09-02-001` | kumbaya | `0x6bD9eeF2…` | WARN | 116.1d | 0.00% | stable/up |
| `spot-swap-base-2026-09-02-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 116.1d | -20.00% | unexitable (errored) |
| `spot-swap-base-2026-12-11-001` | uniswap-v3-base | `0x94bfc057…` | ALLOW | 15.6d | 0.00% | stable/up |
| `passive-lp-kumbaya-2026-12-11-001` | kumbaya | `0x6bD9eeF2…` | WARN | 15.6d | 0.00% | stable/up |
| `spot-swap-base-2026-12-11-002` | uniswap-v3-base | `0x46880b40…` | ALLOW | 15.6d | 0.00% | stable/up |

- count: **631** (613 resolved at 7d, 26 loss-flagged)
- avg P&L per entry: **-3.23%**
- median P&L per entry: **0.00%**
- win rate (P&L ≥ 0): **88.0%** (555 wins)
- worst entry: -50.00% · best entry: 85.71%
- equal-weight portfolio: starting $1 per entry → **-3.23% return**

## Hypothetical: every ALLOW probe as an entry

Counterfactual portfolio — if we'd been more aggressive and entered every ALLOW signal at every probe cycle.

### All entries
- count: **50088** (47740 resolved at 7d, 7748 loss-flagged)
- avg P&L per entry: **-8.81%**
- median P&L per entry: **0.00%**
- win rate (P&L ≥ 0): **77.4%** (38760 wins)
- worst entry: -85.71% · best entry: 85.71%
- equal-weight portfolio: starting $1 per entry → **-8.81% return**

### Safe cohort only
- count: **49285** (46963 resolved at 7d, 7650 loss-flagged)
- avg P&L per entry: **-8.84%**
- median P&L per entry: **0.00%**
- win rate (P&L ≥ 0): **77.3%** (38098 wins)
- worst entry: -85.71% · best entry: 85.71%
- equal-weight portfolio: starting $1 per entry → **-8.84% return**

### Risky cohort only
- count: **803** (777 resolved at 7d, 98 loss-flagged)
- avg P&L per entry: **-7.00%**
- median P&L per entry: **0.00%**
- win rate (P&L ≥ 0): **82.4%** (662 wins)
- worst entry: -50.00% · best entry: 8.11%
- equal-weight portfolio: starting $1 per entry → **-7.00% return**

## How to read this

- **Real intents** is the honest answer: "if we'd actually deployed every strategy intent the system produced, what's the realized P&L?" Currently a tiny sample.
- **Hypothetical** is the exploratory answer: what if we'd entered every ALLOW signal? Bigger sample, but more aggressive than our actual strategy gates would allow.
- A passive LP's value moves roughly with pool TVL — that's the drift model. Catastrophic loss = LOSS patch flagged → -50% assumption.
- We don't simulate fees. Real LPs earn ~0.3-1% per week from trading fees in liquid pools, so realized P&L would be higher than shown. Conservative bias is intentional.

Raw data: [`metrics/simtrade-pnl.json`](simtrade-pnl.json). Source: [`scripts/compute-simtrade-pnl.ts`](../scripts/compute-simtrade-pnl.ts).
