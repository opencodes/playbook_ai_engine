# Step 08: FlowOps core skeleton (Node microservice)

> Cursor: read `00-overview.md` first. Do only this step.

## Goal

The Node.js + TypeScript service in `services/core/` with its foundations: config, DB access, the incident state machine, the hash-chained audit writer, a Postgres-backed job runner, and data loading from `data/`. No business logic yet; later steps plug modules into this.

## Before you start

- Steps 01 to 07 done.

## Tasks

1. Fastify + TypeScript (strict), `pg`, `zod`, `pino` logging, `tsx` dev, `vitest`. Port 8000.
2. Layout:
   ```
   services/core/src/
     server.ts              Fastify app, route registration
     config.ts              zod-validated env
     db.ts                  pg Pool, withTransaction(fn)
     ids.ts                 FO-YYYY-NNNN, RUN-NNNN, AP-NNNN generators (DB sequences)
     data/loader.ts         load inventory, action catalogue, policy.yaml, playbooks into memory + upsert into DB tables
     audit/audit.ts         appendAudit(tx, {incidentId, actorType, actorId, eventType, payload})
     workflow/states.ts     state list + allowed transitions table
     workflow/transition.ts transition(tx, incidentId, to, reason, data)
     jobs/runner.ts         polls jobs table every second, runs handlers by kind
     modules/               empty folders: intake, enrichment, classification, retrieval, planning, policy, approvals, executor, verifier, feedback, llm
   ```
3. **Audit writer**: inside the caller's transaction, read the last row's `hash` with `SELECT ... ORDER BY seq DESC LIMIT 1 FOR UPDATE`, compute `hash = sha256(prev_hash + canonical_json(row))`, insert. Add `verifyChain(incidentId?)` that recomputes and reports the first broken `seq`.
4. **State machine**: a table of allowed transitions exactly as in the "Lifecycle and test data" tab. `transition()` rejects anything else, updates `incidents.status` and `updated_at`, and writes an `incident.state_changed` audit event with `{from, to, reason}` in the same transaction.
5. **Job runner**: `scheduleJob(tx, kind, incidentId, runAt, payload)`; runner picks due `pending` jobs with `FOR UPDATE SKIP LOCKED`, marks running, calls the handler, marks done or failed (max 3 attempts). Handlers registered by later steps (approval expiry, soak checks, watch end).
6. **Routes** for now: `GET /health` (db, rag, sim, ollama reachable), `GET /api/incidents`, `GET /api/incidents/:id` (incident + classifications + runs + approvals + audit timeline), `GET /api/audit/verify`.
7. **LLM client** in `modules/llm/client.ts`: wraps the `ollama` JS package; `chatJson(schema: zod, system, user)` sends `format` = JSON schema derived from the zod schema (use `zod-to-json-schema`), parses, validates, retries once on invalid output, throws `LlmOutputError` after that. Log model, latency and token counts.
8. Add `make dev-core`.
9. Tests: allowed and forbidden transitions; audit chain verifies, then a manually broken hash (in a test DB) is detected; job runner runs a due job once; data loader rejects a playbook with an unknown action.

## Checkpoint

- [ ] `make dev-core` starts; `GET /health` shows db, rag, sim and ollama `ok`.
- [ ] Action catalogue and playbooks appear in `action_types` and `playbooks` tables after start.
- [ ] A test creates an incident and moves it `received → normalized`; moving `received → closed` throws.
- [ ] `GET /api/audit/verify` returns `{ok: true}`.
- [ ] `npm test` passes in `services/core`.

## Commit

`feat(core): node service skeleton, state machine, audit chain, jobs (step 08)`
