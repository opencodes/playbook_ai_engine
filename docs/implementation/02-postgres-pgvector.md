# Step 02: Postgres with pgvector, and the full schema

> Cursor: read `00-overview.md` first. Do only this step.

## Goal

Run Postgres 16 with the pgvector extension in Docker and create every table FlowOps needs, using plain SQL migration files.

## Before you start

- Step 01 is done. `.env` exists with `DATABASE_URL`.

## Tasks

1. Add a `postgres` service to `docker-compose.yml`:
   - image `pgvector/pgvector:pg16`
   - user, password and database all `flowops`
   - port `5432:5432`, named volume `pgdata`, a healthcheck using `pg_isready`
2. Create `db/migrations/` with numbered SQL files and a tiny runner script `db/migrate.sh` that applies files in order and records them in a `schema_migrations` table (skip files already applied). Use `psql` inside the container (`docker compose exec`), so nothing extra is installed on the host.
3. `001_extensions.sql`: `CREATE EXTENSION IF NOT EXISTS vector;` and `pgcrypto`.
4. `002_inventory.sql`: `customers(id, name)`, `sites(id, customer_id, name, city)`, `devices(id, site_id, role, model, wan_interface, wan_gateway, users_served, mgmt_url)`.
5. `003_knowledge.sql`:
   - `kb_sources(id text pk, type text check in ('guide','ticket','playbook','incident'), title, path, owner, review_date, created_at)`
   - `kb_chunks(id text pk, source_id fk, chunk_no int, type, category, content text, metadata jsonb, content_tsv tsvector GENERATED ALWAYS AS (to_tsvector('english', content)) STORED, embedding vector(1024), created_at)`
   - HNSW index on `embedding` with `vector_cosine_ops`; GIN index on `content_tsv`; btree on `type`.
6. `004_incidents.sql`:
   - `raw_reports(id, channel, sender, raw_text, received_at, incident_id null)`
   - `incidents(id text pk, status text, customer_id, site_id, device_id, symptom, pattern, scope, urgency, extracted jsonb, parent_id, created_at, updated_at, resolved_at, closed_at)` with a check constraint listing every state from the overview
   - `classifications(id, incident_id, category, subcategory, confidence numeric, method, evidence jsonb, ruled_out jsonb, model, created_at)`
   - `evidence_snapshots(id, incident_id, kind ('before','after','soak'), data jsonb, taken_at)`
7. `005_playbooks.sql`:
   - `action_types(id text pk, name, risk_tier int check 0..3, method, path_template, param_schema jsonb, rollback_action_id)`
   - `playbooks(id, version int, status ('draft','approved','retired'), category, title, steps jsonb, success_criteria jsonb, success_count int default 0, run_count int default 0, primary key (id, version))`
   - `playbook_runs(id, incident_id, playbook_id, playbook_version, params jsonb, status, started_at, ended_at)`
   - `step_executions(id, run_id, step_no, action_type_id, params jsonb, policy_decision, policy_rule, approval_id, request jsonb, response jsonb, status, started_at, ended_at)`
8. `006_approvals_verification.sql`:
   - `approvals(id, incident_id, run_id, step_no, requested_from, payload jsonb, decision ('approve_now','approve_window','try_alternative','reject','expired') null, decided_by, comment, requested_at, decided_at, expires_at)`
   - `verifications(id, run_id, check_name, expected, observed, passed bool, checked_at)`
   - `feedback(id, incident_id, source ('engineer','customer','system'), field, old_value, new_value, comment, created_at)`
9. `007_audit_jobs.sql`:
   - `audit_events(seq bigserial pk, incident_id, actor_type ('system','agent','human','policy','executor','verifier','customer'), actor_id, event_type, payload jsonb, prev_hash text, hash text, created_at)` plus a rule or trigger that blocks UPDATE and DELETE on this table
   - `jobs(id, kind, incident_id, run_at timestamptz, payload jsonb, status ('pending','running','done','failed'), attempts int, last_error)` with an index on `(status, run_at)`
10. Wire `make migrate` to `db/migrate.sh`.

## Files to create

- `docker-compose.yml` (updated), `db/migrate.sh`, `db/migrations/001..007_*.sql`

## Checkpoint

- [ ] `make up` then `docker compose ps` shows postgres healthy.
- [ ] `make migrate` applies 7 files; running it again applies 0.
- [ ] `docker compose exec postgres psql -U flowops -c "\dx"` lists `vector`.
- [ ] `\dt` lists all tables above.
- [ ] This works: `SELECT '[1,2,3]'::vector(3) <=> '[1,2,4]'::vector(3);` returns a small number.
- [ ] `UPDATE audit_events SET hash='x';` fails with an error (append-only).
- [ ] Inserting an incident with `status='banana'` fails.

## Commit

`feat(db): postgres + pgvector and full schema (step 02)`
