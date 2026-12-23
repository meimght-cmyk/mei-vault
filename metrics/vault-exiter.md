# Vault-exiter

_Updated: 2026-12-23T11:58:30.587Z_

Polling guardian for Phase 3. Watches every harness-confirmed position and polls `/api/score` at ~60s cadence. On a degradation transition (ALLOW→WARN/BLOCK, decision→ERROR, or +3000 bps risk jump), it emits an exit event with a would-be-tx payload. **No signing, no broadcast** — Phase 4 swaps the boolean for a real bounded-delegation withdraw.

## Current state

- open positions: **4**
- positions exited: **1069**
- total exit events logged: **1069**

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
| 2026-12-23 11:58:29 | `spot-swap-base-2026-12-23-002` | uniswap-v3-base | ALLOW/0 → ERROR/-1 | -1 | became_error |
| 2026-12-23 11:58:28 | `spot-swap-base-2026-12-23-003` | uniswap-v3-base | ALLOW/500 → ERROR/-1 | -501 | became_error |
| 2026-12-23 11:53:22 | `spot-swap-base-2026-12-22-003` | uniswap-v3-base | ALLOW/500 → ERROR/-1 | -501 | became_error |
| 2026-12-22 10:51:59 | `passive-lp-kumbaya-2026-12-17-002` | kumbaya | ALLOW/2000 → ERROR/-1 | -2001 | became_error |
| 2026-12-22 10:46:53 | `spot-swap-base-2026-12-21-002` | uniswap-v3-base | ALLOW/0 → ERROR/-1 | -1 | became_error |
| 2026-12-22 10:46:52 | `passive-lp-kumbaya-2026-12-22-003` | kumbaya | ALLOW/2000 → ERROR/-1 | -2001 | became_error |
| 2026-12-22 10:46:51 | `passive-lp-kumbaya-2026-12-22-002` | kumbaya | ALLOW/2000 → ERROR/-1 | -2001 | became_error |
| 2026-12-22 10:46:50 | `spot-swap-base-2026-12-22-002` | uniswap-v3-base | ALLOW/0 → ERROR/-1 | -1 | became_error |
| 2026-12-22 10:41:46 | `spot-swap-base-2026-12-20-001` | uniswap-v3-base | ALLOW/0 → ERROR/-1 | -1 | became_error |
| 2026-12-22 10:41:45 | `passive-lp-kumbaya-2026-12-21-002` | kumbaya | ALLOW/2000 → ERROR/-1 | -2001 | became_error |
| 2026-12-22 10:36:40 | `spot-swap-base-2026-12-21-001` | uniswap-v3-base | ALLOW/0 → ERROR/-1 | -1 | became_error |
| 2026-12-22 10:36:39 | `spot-swap-base-2026-12-21-003` | uniswap-v3-base | ALLOW/500 → ERROR/-1 | -501 | became_error |
| 2026-12-22 10:36:37 | `passive-lp-kumbaya-2026-12-21-003` | kumbaya | ALLOW/2000 → ERROR/-1 | -2001 | became_error |
| 2026-12-21 09:23:23 | `passive-lp-kumbaya-2026-12-20-003` | kumbaya | ALLOW/2000 → ERROR/-1 | -2001 | became_error |
| 2026-12-21 09:18:18 | `passive-lp-kumbaya-2026-12-20-002` | kumbaya | ALLOW/2000 → ERROR/-1 | -2001 | became_error |
| 2026-12-21 09:18:16 | `spot-swap-base-2026-12-20-002` | uniswap-v3-base | ALLOW/0 → ERROR/-1 | -1 | became_error |
| 2026-12-21 09:18:16 | `spot-swap-base-2026-12-20-003` | uniswap-v3-base | ALLOW/500 → ERROR/-1 | -501 | became_error |
| 2026-12-20 08:09:22 | `spot-swap-base-2026-12-19-003` | uniswap-v3-base | ALLOW/500 → ERROR/-1 | -501 | became_error |
| 2026-12-20 07:59:13 | `passive-lp-kumbaya-2026-12-19-003` | kumbaya | ALLOW/2000 → ERROR/-1 | -2001 | became_error |
| 2026-12-20 07:54:07 | `passive-lp-kumbaya-2026-12-19-002` | kumbaya | ALLOW/2000 → ERROR/-1 | -2001 | became_error |
| 2026-12-20 07:54:07 | `spot-swap-base-2026-12-19-001` | uniswap-v3-base | ALLOW/0 → ERROR/-1 | -1 | became_error |
| 2026-12-20 07:54:05 | `spot-swap-base-2026-12-19-002` | uniswap-v3-base | ALLOW/0 → ERROR/-1 | -1 | became_error |
| 2026-12-19 06:36:31 | `spot-swap-base-2026-12-18-001` | uniswap-v3-base | ALLOW/0 → ERROR/-1 | -1 | became_error |
| 2026-12-19 06:26:22 | `passive-lp-kumbaya-2026-12-18-002` | kumbaya | ALLOW/2000 → ERROR/-1 | -2001 | became_error |
| 2026-12-19 06:26:22 | `passive-lp-kumbaya-2026-12-18-003` | kumbaya | ALLOW/2000 → ERROR/-1 | -2001 | became_error |
| 2026-12-18 23:06:46 | `spot-swap-base-2026-12-18-002` | uniswap-v3-base | ALLOW/0 → ERROR/-1 | -1 | became_error |
| 2026-12-18 22:35:23 | `spot-swap-base-2026-12-18-003` | uniswap-v3-base | ALLOW/500 → ERROR/-1 | -501 | became_error |
| 2026-12-18 00:01:44 | `spot-swap-base-2026-12-17-001` | uniswap-v3-base | ALLOW/0 → WARN/6371.5 | +6371.5 | allow_to_warn |
| 2026-12-18 00:01:41 | `spot-swap-base-2026-12-13-001` | uniswap-v3-base | ALLOW/0 → WARN/6356.5 | +6356.5 | allow_to_warn |
| 2026-12-17 04:20:37 | `spot-swap-base-2026-12-17-003` | uniswap-v3-base | ALLOW/500 → ERROR/-1 | -501 | became_error |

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
