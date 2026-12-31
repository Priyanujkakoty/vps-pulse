# VPS Pulse — TS v2b Live Status (Netlify)

Read-only status board for the TS v2b live trading VPS.

## Deploy (Netlify)
1. Drag this whole folder (`vps-pulse/`) onto Netlify's deploys page, **or** push it to a GitHub repo and connect it.
2. No build command, no environment variables. Publish directory = this folder root.
3. The page reads `status.json` (same folder) and auto-refreshes every 60s.

## Format
`index.html` + `status.json`. The VPS writer (cron, every 5 min) overwrites `status.json` with fresh numbers. Until the writer is pointed at Netlify, the page shows the bundled sample snapshot and a "stale data" warning after 15 min — by design.

### status.json fields
| field | meaning |
|---|---|
| `generated_at` | ISO timestamp of the snapshot (UTC) |
| `system_ok` | master health flag → drives the top banner |
| `service_active`, `autotrading`, `experts_loaded`, `verifier_pass` | health pills |
| `equity`, `balance`, `day_anchor`, `start_balance` | money anchor points |
| `day_pnl`, `all_pnl` | derived on the page if `all_pnl` omitted |
| `daily_floor`, `trailing_floor` | risk floors + headroom bars |
| `aggregate_cap`, `aggregate_pct`, `open_risk_usd`, `open_positions`, `open_orders`, `blocked` | AquaGuard state |
| `uptime`, `last_backup` | host info (strings) |
| `recent_trades[]` | last fills: symbol, direction, entry, exit, net_r |
| `alerts[]` | plain-English alert strings (empty = all clear) |
| `pairs[]` | per-pair: mode (live/shadow), signals, selected, tp/sl counts, parity |

This page contains **no secrets** — no account password, keys, or IPs. It is read-only and cannot control trading.
