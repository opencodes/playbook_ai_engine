# Step 11: Retrieval and playbook planning

> Cursor: read `00-overview.md` first. Do only this step.

## Goal

For a `classified` incident, call the RAG builder's `/search`, give the LLM the evidence, the retrieved chunks and the playbook library, and get back a chosen playbook with filled parameters and citations. Create a `playbook_runs` row and move to `planned`. If nothing fits, the LLM drafts a playbook and the incident goes to `draft_review`. This is B3 to B7 in the Q1 data flow.

## Before you start

- Steps 06 and 10 done.

## Tasks

1. `modules/retrieval/client.ts`: build the search text = extracted symptom + key evidence phrases (e.g. `memory 91%`, `session table full`, `WAN no errors`, `long uptime`); call `POST {RAG_URL}/search` with `types: [guide, ticket, playbook]`, `top_k: 5`, and the evidence object. Audit `rag.searched` with the result ids and scores.
2. Also feed the top 2 ticket results into the LLM classification prompt from step 10 as "similar past incidents" (small change in step 10's prompt builder).
3. `modules/planning/plan.ts`: prompt the LLM with:
   - instructions: choose only from the playbook library list; never write device commands; fill params only from inventory and evidence; cite chunk ids
   - the incident, evidence summary, classification, retrieved chunks (id + text), playbook library (id, version, category, title, required params)
   - output schema: `{playbook_id: string|null, playbook_version: number|null, params: Record<string, string|number>, alternative_playbook_or_action: string|null, citations: string[], summary_for_humans: string, no_fit_reason: string|null}`
4. **Validate** the LLM output in code, not by trust:
   - playbook exists, status `approved`, version matches
   - every required param present and of the right type; `device_id` equals the incident's device
   - numeric params inside the action's `param_schema` limits (for example `off_seconds` 60 to 600)
   - citations exist in the search results
   Invalid → retry once with the validation errors in the prompt → still invalid → `triage`.
5. Valid → create `playbook_runs` (status `planned`), store `summary_for_humans`, transition `classified → planned`, schedule `policy`.
6. No fit → ask the LLM for a draft playbook using only actions from the catalogue; validate the same way; save in `playbooks` with status `draft`; transition to `draft_review`. Route `POST /api/playbooks/:id/:version/approve-draft {engineer}` sets it `approved` for this run and moves `draft_review → planned`.
7. Tests (RAG and LLM mocked): Q1 path yields PB-RTR-CACHE-001 v2 with `off_seconds: 180`; LLM returning `off_seconds: 5000` is rejected; LLM returning an unknown playbook is rejected; no-fit path creates a draft.

## Checkpoint

- [ ] Post Q1 with the simulator in `cache_clogged`. The incident reaches `planned`.
- [ ] `GET /api/incidents/<id>` shows a run with PB-RTR-CACHE-001 v2, params including `device_id: BR12-RTR01` and `off_seconds: 180`, and citations including KB-0057.
- [ ] Audit shows `rag.searched` with KB-0057 and INC-1902 in the results.
- [ ] `npm test` passes.

## Commit

`feat(core): rag retrieval and validated llm playbook planning (step 11)`
