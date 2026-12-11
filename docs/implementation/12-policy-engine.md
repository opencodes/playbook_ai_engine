# Step 12: Policy engine

> Cursor: read `00-overview.md` first. Do only this step.

## Goal

A deterministic policy engine (no LLM) that reads `data/policy.yaml` and decides for each playbook step: `auto`, `approve` (with which options), or `block`. It records the rule that fired. A `planned` run moves to `awaiting_approval` (after running the tier 0 steps that come before the first gated step) or straight to `executing` if everything is tier 0.

## Before you start

- Step 11 done. `data/policy.yaml` and `data/action_catalogue.json` exist.

## Tasks

1. `modules/policy/engine.ts`: `evaluate(step, context) → {decision, rule_id, approval_group?, options?}`. Context = action type, incident (urgency, flags), classification confidence, device role.
2. Load and validate `policy.yaml` with zod at startup; refuse to start on an invalid file.
3. Rules are evaluated top to bottom, first match wins, as written in step 04. Conditions supported: `tier`, `tier_in`, `confidence_gte`, `device_role`, `action_in`, `urgency_contains`, `flag`. Keep the condition language tiny.
4. `policy` job handler for a run:
   - evaluate every step; write `step_executions` rows with `policy_decision` and `policy_rule` (status `pending`)
   - any `block` → run status `blocked`, incident `escalated` with reason, audit `policy.blocked`
   - otherwise mark which leading tier 0 steps can run now (steps before the first `approve`), and hand them to the executor (step 14 implements execution; for now leave a job `execute_auto_steps`)
   - if any step needs approval → create the approval request (step 13 implements; for now leave a job `request_approval`) and transition to `awaiting_approval`
   - if none → transition to `executing`
5. Steps marked `notify_customer` in the cache playbook run only **after** approval (playbook step has `after_approval: true`); respect that flag.
6. Route `GET /api/policy/simulate?incident=<id>` returns the decision table without changing anything (useful in the UI and for debugging).
7. Tests: the Q1 run gives auto for steps 1 to 4, approve for power_cycle with options [approve_now, approve_window, try_alternative, reject] because urgency is medium-high or the `service_degraded` flag is set; a fake `factory_reset` step blocks; an action not in the catalogue blocks; policy file with a typo fails startup.

## Checkpoint

- [ ] Q1 incident moves `planned → awaiting_approval`.
- [ ] `step_executions` for the run shows `auto` for steps 1 to 4, `approve` for step 6 with rule id, and the notify step waiting for approval.
- [ ] `GET /api/policy/simulate?incident=<id>` shows the same table.
- [ ] No device change call appears in the simulator's `/sim/calls`.
- [ ] `npm test` passes.

## Commit

`feat(core): deterministic policy engine from policy.yaml (step 12)`
