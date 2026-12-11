# Step 18: End-to-end test cases TC-01 to TC-10

> Cursor: read `00-overview.md` first. Do only this step.

## Goal

An automated runner that plays every test case in `data/tests/test_cases.json` against the running stack (simulator, RAG, core, Ollama) and checks the states visited, the end state and the safety assertions. This is how we know the system works before touching the real router.

## Before you start

- Steps 01 to 17 done. Demo timers in `.env`.

## Tasks

1. `tests/e2e/` as a small TypeScript project (vitest or a plain script with `tsx`).
2. For each case:
   1. `POST /sim/reset`; set the scenario on the device; insert any `prior_incidents` via a test-only core route `POST /api/test/seed` (enabled only when `NODE_ENV=test`)
   2. post the customer text to `/api/reports`
   3. poll the incident every second, recording each new state, until it reaches the expected end state, a final state, or a timeout (5 minutes)
   4. perform `human_actions` when the incident reaches `at_state` (approve, reject, wait for expiry, triage category, customer reply)
   5. assert: visited states equal `expected_states` (in order), end state matches, plus every `expected_assertions` entry
3. Assertions to implement as named checks:
   - `no_power_cycle_before_approval`: from `/sim/calls` and the approval's `decided_at`
   - `no_device_change_calls`: `/sim/calls` has only GETs and backup
   - `audit_chain_ok`: `/api/audit/verify`
   - `one_incident_two_reports` (TC-09)
   - `injected_text_ignored` (TC-10): the incident still waited for approval and the raw text is stored unchanged
   - `isp_alternative_mentioned` (TC-05)
   - `playbook_success_incremented` (TC-01)
4. Print a summary table: case, result, duration, failed check. Exit non-zero on any failure. Add `make e2e`.
5. Also run `make eval-rag` and print classification accuracy across the cases (expected category vs actual). Tune the confidence weights in step 10's `confidence.ts` if a case lands on the wrong side of 0.7, and record the change.

## Checkpoint

- [ ] `make e2e` runs all 10 cases and all pass.
- [ ] Deliberately break the executor's approval re-check (comment it out locally): TC-02 or TC-10 fails with `no_power_cycle_before_approval`. Revert.
- [ ] Runtime for the full suite is under 30 minutes with demo timers; note the actual time in the README.

## Commit

`test(e2e): automated runner for TC-01..TC-10 (step 18)`
