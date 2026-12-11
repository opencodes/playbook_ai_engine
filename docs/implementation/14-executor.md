# Step 14: Executor

> Cursor: read `00-overview.md` first. Do only this step.

## Goal

Run playbook steps against the device API: tier 0 steps automatically, gated steps only when an approval record says so. Take a config backup first, power-cycle the router, and poll until it is reachable again or the timeout runs out.

## Before you start

- Steps 12 and 13 done. Simulator running.

## Tasks

1. Extend `modules/executor/deviceClient.ts` with change calls: `backupConfig, compareConfig, clearSessionTable, powerCycle(offSeconds), restoreConfig(backupId)`. Keep all paths in one map built from `action_catalogue.json` (`path_template`), so switching to the real API in step 19 means editing data, not code.
2. `modules/executor/execute.ts`:
   - `executeStep(stepExecutionId)`: load the step, **re-check** that its policy decision is `auto` or that a linked approval with decision `approve_now`/`approve_window` exists. If not, refuse and audit `executor.refused`. This is the last line of defence.
   - resolve params (`{{device_id}}` etc.), call the device client, store `request`, `response`, timings and status in `step_executions`, audit `executor.step_done` or `executor.step_failed`
   - a step with `on_fail: stop` stops the run → incident `escalated`
3. `execute_auto_steps` job: runs the leading tier 0 steps (health, counters, backup, compare). If `compareConfig` shows unsaved changes → stop and escalate (`unsaved_config`). Store the backup id on the run and update the open approval's payload.
4. `execute_gated_steps` job: transition to `executing`; run `notify_customer` (writes a customer message record and audit; real sending is out of scope); run `power_cycle`; then `wait_until_reachable`.
5. `wait_until_reachable`: implement as a repeating job, not a sleep loop. Poll `health` every 5 s (scaled); success when reachable and `uptime_s` is smaller than the time since the power-cycle call (proves a real restart). Timeout `DEVICE_RETURN_TIMEOUT_SECONDS` → incident `escalated` with reason `device_not_back`, message "dispatch on-site support", and the backup id in the record.
6. One run per device at a time: take a Postgres advisory lock on the device id for the gated part; a second run waits or escalates.
7. Tests (simulator in test mode with `SIM_TIME_SCALE=0.01`): auto steps run without approval; gated step refuses without approval; full approve → power-cycle → reachable path; `never_returns` → escalated with `device_not_back`; unsaved config stops the run.

## Checkpoint

- [ ] Q1 incident: after step 12, steps 1 to 4 have run and the approval payload shows a real backup id.
- [ ] Approve now via the API: `/sim/calls` shows `power-cycle` **after** the approval time; the incident goes `executing` and the run records the device coming back with a small uptime.
- [ ] With scenario `never_returns`, the incident ends `escalated` with `device_not_back` after the timeout.
- [ ] Calling `executeStep` directly on the gated step without approval is refused and audited.
- [ ] `npm test` passes.

## Commit

`feat(core): executor with approval re-check, backup, power cycle, polling (step 14)`
