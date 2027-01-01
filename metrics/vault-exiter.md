# Vault-exiter

_Updated: 2027-01-01T01:00:10.149Z_

Polling guardian for Phase 3. Watches every harness-confirmed position and polls `/api/score` at ~60s cadence. On a degradation transition (ALLOW→WARN/BLOCK, decision→ERROR, or +3000 bps risk jump), it emits an exit event with a would-be-tx payload. **No signing, no broadcast** — Phase 4 swaps the boolean for a real bounded-delegation withdraw.

## Current state

- open positions: **2**
- positions exited: **1111**
- total exit events logged: **1111**

## Trigger rules

| trigger | condition |
|---|---|
| `allow_to_warn` | entry decision was ALLOW, current is WARN |
| `allow_to_block` | entry decision was ALLOW, current is BLOCK |
| `became_error` | current decision is ERROR (pool unreachable / state corrupt) |
| `risk_jump` | live riskBps − entry riskBps ≥ 3000 |

## Recent exit events (last 30)

| ts | intent | protocol | entry → current | drift | trigger |
|---|---|---|---|---|---|
| 2026-12-31 22:37:59 | `spot-swap-base-2026-12-31-003` | uniswap-v3-base | ALLOW/500 → ERROR/-1 | -501 | became_error |
| 2026-12-31 22:32:54 | `spot-swap-base-2026-12-31-002` | uniswap-v3-base | ALLOW/0 → ERROR/-1 | -1 | became_error |
| 2026-12-31 22:27:47 | `passive-lp-kumbaya-2026-12-31-003` | kumbaya | ALLOW/2000 → ERROR/-1 | -2001 | became_error |
| 2026-12-31 22:27:47 | `spot-swap-base-2026-12-31-001` | uniswap-v3-base | ALLOW/0 → ERROR/-1 | -1 | became_error |
| 2026-12-30 21:21:13 | `passive-lp-kumbaya-2026-12-30-003` | kumbaya | ALLOW/2000 → ERROR/-1 | -2001 | became_error |
| 2026-12-30 21:11:05 | `passive-lp-kumbaya-2026-12-29-002` | kumbaya | ALLOW/2000 → ERROR/-1 | -2001 | became_error |
| 2026-12-30 21:06:00 | `spot-swap-base-2026-12-29-001` | uniswap-v3-base | ALLOW/0 → ERROR/-1 | -1 | became_error |
| 2026-12-30 21:05:59 | `spot-swap-base-2026-12-30-001` | uniswap-v3-base | ALLOW/0 → ERROR/-1 | -1 | became_error |
| 2026-12-30 21:00:53 | `spot-swap-base-2026-12-29-003` | uniswap-v3-base | ALLOW/500 → ERROR/-1 | -501 | became_error |
| 2026-12-30 21:00:53 | `spot-swap-base-2026-12-29-002` | uniswap-v3-base | ALLOW/0 → ERROR/-1 | -1 | became_error |
| 2026-12-30 21:00:51 | `passive-lp-kumbaya-2026-12-29-003` | kumbaya | ALLOW/2000 → ERROR/-1 | -2001 | became_error |
| 2026-12-30 21:00:49 | `spot-swap-base-2026-12-28-003` | uniswap-v3-base | ALLOW/500 → ERROR/-1 | -501 | became_error |
| 2026-12-30 21:00:49 | `spot-swap-base-2026-12-30-003` | uniswap-v3-base | ALLOW/500 → ERROR/-1 | -501 | became_error |
| 2026-12-30 21:00:48 | `spot-swap-base-2026-12-30-002` | uniswap-v3-base | ALLOW/0 → ERROR/-1 | -1 | became_error |
| 2026-12-29 19:48:35 | `spot-swap-base-2026-12-28-001` | uniswap-v3-base | ALLOW/0 → ERROR/-1 | -1 | became_error |
| 2026-12-29 19:38:28 | `passive-lp-kumbaya-2026-12-28-002` | kumbaya | ALLOW/2000 → ERROR/-1 | -2001 | became_error |
| 2026-12-29 19:38:27 | `passive-lp-kumbaya-2026-12-28-003` | kumbaya | ALLOW/2000 → ERROR/-1 | -2001 | became_error |
| 2026-12-29 19:38:26 | `spot-swap-base-2026-12-28-002` | uniswap-v3-base | ALLOW/0 → ERROR/-1 | -1 | became_error |
| 2026-12-27 17:54:53 | `passive-lp-kumbaya-2026-12-27-003` | kumbaya | ALLOW/2000 → ERROR/-1 | -2001 | became_error |
| 2026-12-27 17:54:41 | `passive-lp-kumbaya-2026-12-27-002` | kumbaya | ALLOW/2000 → ERROR/-1 | -2001 | became_error |
| 2026-12-27 17:54:25 | `spot-swap-base-2026-12-27-001` | uniswap-v3-base | ALLOW/0 → ERROR/-1 | -1 | became_error |
| 2026-12-27 17:54:10 | `spot-swap-base-2026-12-27-003` | uniswap-v3-base | ALLOW/500 → ERROR/-1 | -501 | became_error |
| 2026-12-27 17:53:54 | `spot-swap-base-2026-12-27-002` | uniswap-v3-base | ALLOW/0 → ERROR/-1 | -1 | became_error |
| 2026-12-27 17:53:39 | `passive-lp-kumbaya-2026-12-26-002` | kumbaya | ALLOW/2000 → ERROR/-1 | -2001 | became_error |
| 2026-12-27 16:06:36 | `spot-swap-base-2026-12-26-001` | uniswap-v3-base | ALLOW/0 → ERROR/-1 | -1 | became_error |
| 2026-12-27 16:06:35 | `passive-lp-kumbaya-2026-12-26-003` | kumbaya | ALLOW/2000 → ERROR/-1 | -2001 | became_error |
| 2026-12-27 11:31:38 | `spot-swap-base-2026-12-26-003` | uniswap-v3-base | ALLOW/500 → WARN/8148 | +7648 | allow_to_warn |
| 2026-12-27 11:31:33 | `spot-swap-base-2026-12-25-003` | uniswap-v3-base | ALLOW/500 → WARN/8148 | +7648 | allow_to_warn |
| 2026-12-27 11:16:16 | `spot-swap-base-2026-12-26-002` | uniswap-v3-base | ALLOW/0 → ALLOW/3000 | +3000 | risk_jump |
| 2026-12-25 14:51:04 | `passive-lp-kumbaya-2026-12-25-002` | kumbaya | ALLOW/2000 → ERROR/-1 | -2001 | became_error |

## How to read this

- An exit event means: "if the vault were holding this position, the guardian would now route a withdraw to the signer."
- Multiple triggers can fire on the same position over time, but once a position is marked `EXITED` it's removed from the watch list.
- Raw events: [`ledger/exit-events.jsonl`](../ledger/exit-events.jsonl). State cache: [`ledger/exit-state.json`](../ledger/exit-state.json).

## What "signer-less" means

✓ load positions from harness-confirmed intents
✓ poll `/api/score` for each
✓ detect degradation transitions
✓ build the would-be-withdraw payload
✗ construct real `decreaseLiquidity` calldata (Phase 4: positionManager ABI + tick math)
✗ sign with a wallet (Phase 4: bounded-delegation signer)
✗ broadcast to chain (Phase 4: `/api/preflight-raw` + `eth_sendRawTransaction`)
