# Step 06: RAG builder, part 2: search

> Cursor: read `00-overview.md` first. Do only this step.

## Goal

Add `POST /search` to the RAG builder: embed the query, run filtered hybrid search (vector + keyword) in pgvector, rerank, and return the top chunks with scores. For Q1 it must rank KB-0057 and INC-1902 at the top and push the WAN-flapping guide down.

## Before you start

- Step 05 done and knowledge ingested.

## Tasks

1. Request model:
   ```json
   {
     "query": "intermittent internet loss, video calls dropping; memory 91%; session table full; WAN no errors",
     "filters": {"types": ["guide", "ticket", "playbook"], "category": null},
     "top_k": 5,
     "evidence": {"wan_flaps": 0, "memory_pct": 91}
   }
   ```
2. Search in one SQL query with two CTEs:
   - `vec`: top 20 by `embedding <=> :qvec` (cosine distance), similarity = `1 - distance`
   - `kw`: top 20 by `ts_rank(content_tsv, plainto_tsquery('english', :query))`
   - union them, apply filters, compute `score = 0.75 * similarity + 0.25 * normalized_keyword_rank`
3. Rerank step (simple, free, explainable), in `app/rerank.py`:
   - small boost (+0.05) if a chunk's metadata category matches `filters.category` when given
   - penalty (−0.15) for chunks whose metadata `contradicted_by` rule matches the evidence; for the hackathon implement one rule: chunks from sources tagged `requires: wan_flaps>0` are penalised when `evidence.wan_flaps == 0`. Add that tag to KB-0031's front matter.
   - keep at most 2 chunks per source, return `top_k`
   - leave a clear extension point to swap in a cross-encoder model later
4. Response:
   ```json
   {"results": [{"chunk_id": "KB-0057#2", "source_id": "KB-0057", "type": "guide", "title": "...", "content": "...", "similarity": 0.89, "keyword_rank": 0.41, "score": 0.77, "reasons": ["vector", "keyword: session table"]}],
    "query_embedding_ms": 120, "search_ms": 8}
   ```
5. Add `scripts/eval_retrieval.py` that runs every query in `data/tests/retrieval_eval.json` and prints hit@3 per query and overall. Add `make eval-rag`.
6. Tests: unit test for the score formula and the flap penalty; integration test that Q1's search text returns KB-0057 in the top 2 and KB-0031 not in the top 3.

## Checkpoint

- [ ] `curl -X POST localhost:8001/search -d @samples/q1_search.json -H 'content-type: application/json'` (create the sample file) returns KB-0057 and INC-1902 in the top 3.
- [ ] KB-0031 is not in the top 3 for Q1.
- [ ] `make eval-rag` shows overall hit@3 of at least 7 of 8. If lower, adjust chunking or weights and note what changed in the README.
- [ ] Search returns in under 2 seconds including the embedding call.
- [ ] `pytest` passes.

## Commit

`feat(rag): hybrid search with rerank and retrieval eval (step 06)`
