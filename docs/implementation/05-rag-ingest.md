# Step 05: RAG builder, part 1: ingestion

> Cursor: read `00-overview.md` first. Do only this step.

## Goal

A Python FastAPI service in `services/rag-builder/` that reads the knowledge files, splits them into chunks, gets a 1,024-number embedding for each chunk from Ollama `bge-m3`, and stores them in `kb_chunks`. This is Pipeline A in the design doc.

## Before you start

- Postgres up and migrated (step 02), Ollama with `bge-m3` (step 03), knowledge files (step 04).

## Tasks

1. Create the project with `uv` or `venv` + `requirements.txt`: `fastapi`, `uvicorn`, `psycopg[binary]`, `pgvector`, `httpx`, `pydantic`, `pydantic-settings`, `python-frontmatter`, `pytest`.
2. Layout:
   ```
   services/rag-builder/
     app/main.py          FastAPI app, routes
     app/config.py        settings from .env
     app/loaders.py       read guides (.md), tickets (.json), playbooks (.json) into Document objects
     app/chunker.py       split Documents into Chunks
     app/embedder.py      call Ollama /api/embed, batch, retry
     app/store.py         upsert kb_sources and kb_chunks
     tests/
   ```
3. **Loaders** produce `Document(id, type, title, category, text, metadata)`:
   - guide: body text from the Markdown, metadata from front matter
   - ticket: text = `"{title}. Symptom: ... Cause: ... Resolution: ..."`
   - playbook: text = title + category + a one-line summary of each step + success criteria (so the playbook is findable by meaning)
4. **Chunker** rules:
   - split by paragraph and sentence, target 60 to 120 words per chunk for these short docs (configurable `CHUNK_TARGET_WORDS`; real docs later use about 300 to 500 tokens)
   - 1 sentence overlap between neighbours
   - prefix every chunk with the document title, so it makes sense alone
   - chunk id = `{doc_id}#{n}` starting at 1
5. **Embedder**: `POST {OLLAMA_URL}/api/embed` with `{"model": EMBED_MODEL, "input": [texts...]}`; batch of 16; assert each vector length equals `EMBED_DIM`; 3 retries with backoff.
6. **Store**: upsert `kb_sources` then delete and re-insert that source's chunks in one transaction (re-ingest is idempotent).
7. **Routes**:
   - `GET /health` → `{status, db, ollama}`
   - `POST /ingest/all` → loads everything under `data/knowledge/`, returns counts per type and per source
   - `POST /ingest/document` → body `{id, type, title, category, text, metadata}`; used later by the feedback loop (step 16)
8. Add `make dev-rag` (uvicorn on 8001 with reload) and `make ingest` (curl `POST /ingest/all`).
9. Tests (`pytest`): chunker splits KB-0057 into 2 to 4 chunks each starting with the title; loader reads all 3 file types; embedder is mocked in unit tests; one integration test marked `@pytest.mark.integration` that ingests KB-0057 for real.

## Checkpoint

- [ ] `make dev-rag` starts; `curl localhost:8001/health` shows db and ollama `ok`.
- [ ] `make ingest` returns 4 guides, 3 tickets, 2 playbooks and a chunk count.
- [ ] `SELECT id, left(content,60) FROM kb_chunks WHERE source_id='KB-0057';` shows `KB-0057#1`, `#2`, ... with the title at the start.
- [ ] `SELECT vector_dims(embedding) FROM kb_chunks LIMIT 1;` returns `1024`.
- [ ] Running `make ingest` twice leaves the same row count.
- [ ] `pytest` passes (unit tests), and `pytest -m integration` passes with Ollama running.

## Commit

`feat(rag): ingestion pipeline with bge-m3 and pgvector (step 05)`
