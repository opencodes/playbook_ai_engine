# Step 07: Device simulator

> Cursor: read `00-overview.md` first. Do only this step.

## Goal

A Node.js + TypeScript service in `services/device-sim/` that pretends to be the device-config API for our 3 routers. It keeps router state in memory, supports power cycling with a real off period, and can be switched into fault scenarios so every test case is repeatable. Everything else is built and tested against this before the real router (step 19).

## Before you start

- Steps 01 to 04 done (inventory and scenario names exist).
- When Rajesh gets the real API spec, the endpoint shapes here should be adjusted to match it. Until then use the shapes below and keep them in one file (`src/contract.ts`) so they are easy to change.

## Tasks

1. Fastify + TypeScript (strict), `tsx` for dev, `vitest` for tests. Port 8002. Bearer token auth using `DEVICE_API_TOKEN`.
2. Router state per device: `reachable, power ('on'|'off'|'booting'), boot_at, uptime_s, cpu_pct, memory_pct, session_table {used, limit}, wan {state, flaps_48h, input_errors, crc_errors}, loss_pct, logs[], config_changes[], running_config, saved_config, backups{}`.
3. Device API endpoints (the contract FlowOps uses):
   | Method | Path | Returns |
   | --- | --- | --- |
   | GET | `/devices/:id/health` | `{reachable, uptime_s, cpu_pct, memory_pct, session_table}` |
   | GET | `/devices/:id/interfaces/:name` | `{name, state, flaps_48h, input_errors, crc_errors}` |
   | GET | `/devices/:id/logs?since=` | `[{time, message}]` |
   | GET | `/devices/:id/config-changes?since=` | `[{time, user, lines}]` |
   | GET | `/devices/:id/ping?target=&count=5` | `{sent, received, loss_pct}` |
   | POST | `/devices/:id/config/backup` | `{backup_id}` |
   | GET | `/devices/:id/config/compare` | `{unsaved_changes: boolean, diff}` |
   | POST | `/devices/:id/session-table/clear` | `{cleared, used_after}` |
   | POST | `/devices/:id/power-cycle` body `{off_seconds}` | `202 {accepted_at}` |
   | POST | `/devices/:id/config/restore` body `{backup_id}` | `{restored}` |
   While a device is off or booting, every endpoint except power-cycle returns `503 {reachable:false}`.
4. Power cycle behaviour: off for `off_seconds * SIM_TIME_SCALE`, then booting for `200 * SIM_TIME_SCALE` seconds, then on with `uptime_s` reset; the scenario decides the health after boot.
5. Scenarios (set per device):
   - `healthy`: memory 45%, table 20%, loss 0%
   - `cache_clogged`: uptime 96 days, memory 91%, table 15,900/16,000, loss 18% in bursts, 214 "session table full" and 37 "low memory" logs; after a power cycle becomes `healthy`
   - `never_returns`: like `cache_clogged`, but after power-cycle stays unreachable
   - `restart_no_fix`: like `cache_clogged`, but after power-cycle memory drops to 34% and loss stays 15%
   - `isp_issue`: memory 44%, table 20%, loss 12%, no session logs
6. Control endpoints (test-only, under `/sim`, no auth needed locally): `POST /sim/reset`, `POST /sim/devices/:id/scenario {name}`, `GET /sim/state`, `GET /sim/calls` (log of every device API call with time, so tests can assert "no power-cycle before approval").
7. Add `make dev-sim`.
8. Tests: each scenario's readings; power-cycle timing with `SIM_TIME_SCALE=0.01`; 503 while off; `/sim/calls` records calls; auth rejects a missing token.

## Checkpoint

- [ ] `make dev-sim` starts on 8002.
- [ ] `POST /sim/devices/BR12-RTR01/scenario {"name":"cache_clogged"}` then `GET /devices/BR12-RTR01/health` shows memory 91.
- [ ] `POST /devices/BR12-RTR01/power-cycle {"off_seconds":180}` returns 202; health returns 503 for about 18 s (with scale 0.1), then healthy values and small uptime.
- [ ] Same with scenario `never_returns` stays 503.
- [ ] `GET /sim/calls` lists the calls just made.
- [ ] `npm test` passes in `services/device-sim`.

## Commit

`feat(sim): device-config API simulator with fault scenarios (step 07)`
