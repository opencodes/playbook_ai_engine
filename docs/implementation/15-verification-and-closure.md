# Step 15: Verification, monitoring and closure

> Cursor: read `00-overview.md` first. Do only this step.

## Goal

After the router is back, prove the fix worked by checking the playbook's success criteria over a soak period, then watch for recurrence, then close the incident with a resolution record and a customer message.

## Before you start

- Step 14 done.

## Tasks

1. `modules/verifier/checks.ts`: evaluate `success_criteria` from the playbook against fresh readings. Criteria format from step 04, e.g. `{"metric": "memory_pct", "op": "<", "value": 70}`. Supported metrics: memory_pct, session_table_pct, loss_pct, session_drop_logs_since_restart, config_matches_backup.
2. After `wait_until_reachable` succeeds: transition `executing → verifying`; take an `after` snapshot; schedule `soak_check` jobs at 0, 50% and 100% of `SOAK_SECONDS`.
3. Each `soak_check` writes `verifications` rows (check, expected, observed, passed). Any failure → incident `escalated` with reason `verification_failed`, include the classification's `ruled_out` alternative (for Q1: upstream ISP) in the escalation note, and mark the run failed (no rollback for a restart; if config does not match the backup, run `restore_config` only after a new approval).
4. All checks pass at the end → transition `verifying → monitoring`, increment the playbook's `success_count` and `run_count`, send the customer message (stored, plus shown in the UI):
   > Your Branch 12 router was restarted at {time} to clear a full memory cache, which was causing the drops. Internet has been stable for {soak} minutes. Please reply if the problem comes back.
   Use the LLM only to make this message friendly; the facts come from the record.
5. Monitoring: schedule `watch_check` every `WATCH_SECONDS / 4` and a `watch_end` at `WATCH_SECONDS`. If a watch check sees loss > 5% or session-drop logs again → `escalated` with reason `recurred_in_watch`. A new customer report on the same device during monitoring links to this incident and also escalates.
6. `watch_end` with no recurrence → transition `monitoring → closed`; write the resolution record on the incident: root cause, resolution, downtime caused, time to resolve, customer confirmed (true if the customer replied positively; a reply is any new report from the sender containing a positive answer, judged by the LLM with a yes/no schema).
7. Route `POST /api/incidents/:id/close` for engineers to close an `escalated` incident with `{engineer, root_cause, resolution}`.
8. Tests: TC-01 readings pass every check; `restart_no_fix` fails the loss check and escalates with the ISP note; recurrence during watch escalates; manual close of an escalated incident works and writes feedback.

## Checkpoint

- [ ] Full Q1 run on the simulator with approve now: the incident ends `closed` after the soak and watch periods (about 3 minutes with demo timers).
- [ ] `verifications` shows memory 91 → under 70 and loss 18 → 0, all passed.
- [ ] Playbook PB-RTR-CACHE-001 `success_count` went up by 1.
- [ ] With `restart_no_fix`, the incident ends `escalated` with `verification_failed` and mentions the ISP.
- [ ] The audit chain verifies for the whole incident.
- [ ] `npm test` passes.

## Commit

`feat(core): verification soak, monitoring window and closure (step 15)`
