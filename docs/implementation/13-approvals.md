# Step 13: Human approval

> Cursor: read `00-overview.md` first. Do only this step.

## Goal

Create approval requests that give the approver everything needed to decide, accept decisions through the API, and expire requests that nobody answers. The UI for this comes in step 17; here it is API only.

## Before you start

- Step 12 done.

## Tasks

1. `request_approval` job handler: build the approval payload and insert into `approvals` with `expires_at = now + APPROVAL_TIMEOUT_SECONDS`, then schedule an `approval_expiry` job at that time. Payload (same as the Worked example):
   ```json
   {
     "incident": "FO-2026-0001", "device": "BR12-RTR01 (edge, 40 users)",
     "diagnosis": "Router cache clogged (confidence 0.86); alternative: upstream ISP",
     "proposed_action": "power_cycle(off_seconds=180)",
     "impact": "Branch fully offline 5 to 8 minutes",
     "safety": "Config backup <id>, no unsaved changes",
     "if_device_does_not_return": "Escalate to on-site support",
     "options": ["approve_now", "approve_window", "try_alternative", "reject"],
     "sources": ["KB-0057#2", "KB-0057#3", "INC-1902"],
     "evidence": {"memory_pct": 91, "session_table_pct": 99, "loss_pct": 18}
   }
   ```
   The backup id is only known after step 14 runs the tier 0 steps; until then show `pending`, and update the payload when the backup completes.
2. Routes:
   - `GET /api/approvals?status=open` → open requests with payload
   - `POST /api/approvals/:id/decision` body `{decision, approver, comment}` with zod validation; only the options offered are accepted; an already decided or expired approval returns 409
3. Decision handling (one transaction each, with audit `approval.decided`):
   - `approve_now` → set `service_degraded` flag; mark gated steps approved; schedule `execute_gated_steps`; incident stays `awaiting_approval` until the executor starts, then `executing`
   - `approve_window` → schedule `execute_gated_steps` at the next window start (config `CHANGE_WINDOW_START=22:00` local time; for demos, `CHANGE_WINDOW_DEMO_SECONDS=30`)
   - `try_alternative` → replace the gated step with the playbook's `alternative` action (`clear_session_table`, tier 1), re-run policy for that step (it will need approval again; keep it simple: create a new approval for it)
   - `reject` → run `cancelled`, incident `escalated` with reason `approval_rejected`
4. `approval_expiry` handler: if still undecided at `expires_at`, set decision `expired`, incident `escalated` with reason `approval_expired`.
5. Record who approved (`decided_by`) and when; the approver's identity is a plain string for the hackathon (no login).
6. Tests: approve_now schedules execution; reject escalates and no change job exists; expiry escalates; deciding twice returns 409; a decision value not offered returns 400.

## Checkpoint

- [ ] Q1 incident in `awaiting_approval` appears in `GET /api/approvals?status=open` with the payload above.
- [ ] `POST /api/approvals/<id>/decision {"decision":"reject","approver":"ravi","comment":"store busy"}` → incident `escalated`; `/sim/calls` has no `power-cycle`.
- [ ] New Q1 incident, no answer: after `APPROVAL_TIMEOUT_SECONDS` it is `escalated` with `approval_expired`.
- [ ] Audit has `approval.requested` and `approval.decided` with approver name.
- [ ] `npm test` passes.

## Commit

`feat(core): approval requests, decisions and expiry (step 13)`
