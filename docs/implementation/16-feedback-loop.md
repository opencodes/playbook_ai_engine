# Step 16: Feedback loop and knowledge reuse

> Cursor: read `00-overview.md` first. Do only this step.

## Goal

Every closed incident becomes new searchable knowledge, engineer corrections are stored as labels, and a simple report shows what keeps happening. This closes the loop back into Pipeline A.

## Before you start

- Steps 05 and 15 done.

## Tasks

1. On `closed` (both automatic and engineer close): build a resolution note:
   `"{site} {device}: {symptom}. Evidence: {key evidence}. Cause: {root_cause}. Fix: {resolution} via {playbook}. Outcome: {verification summary}. Recurred: no."`
   Send it to `POST {RAG_URL}/ingest/document` with `{id: <incident id>, type: 'incident', title, category, text, metadata: {device_id, playbook_id, closed_at}}`. Audit `feedback.indexed`. Failure to index must not block closing; retry with a job.
2. Corrections become feedback rows: triage category set by an engineer, an approver choosing `try_alternative`, a draft playbook approved, a manual close. Each writes `feedback(source, field, old_value, new_value)`.
3. Route `GET /api/reports/weekly` returning:
   - incidents by category and end state
   - playbook success rate (`success_count / run_count`)
   - repeat devices (same fix twice in 30 days)
   - average time to resolve, and how many needed a human beyond approval
4. Route `GET /api/feedback/labels.csv` exporting incident text + final category for future classifier training.
5. Tests: closing an incident calls ingest with the right payload (RAG mocked); weekly report counts on a seeded set; labels export has one row per closed incident.

## Checkpoint

- [ ] After a full Q1 run closes, `SELECT id FROM kb_chunks WHERE source_id = '<incident id>';` returns at least one row.
- [ ] Posting a new Q1-like report ("branch 12 internet on off again, calls dropping") and calling `/search` shows the new incident chunk in the top 5.
- [ ] Because of the repeat rule (step 10), that new report goes to `triage`, not to another automatic restart.
- [ ] `GET /api/reports/weekly` shows PB-RTR-CACHE-001 with its success rate.
- [ ] `npm test` passes.

## Commit

`feat(core): feedback loop indexes closed incidents, weekly report (step 16)`
