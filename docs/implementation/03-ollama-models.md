# Step 03: Ollama, the LLM and the embedding model

> Cursor: read `00-overview.md` first. Do only this step.

## Goal

Run Ollama locally with a free reasoning model and a free 1,024-dimension embedding model, and prove both work from the command line and from a small script.

## Before you start

- Steps 01 and 02 done.
- At least 8 GB free RAM (16 GB recommended) and about 7 GB free disk.

## Tasks

1. Install Ollama on the host (macOS: the app from ollama.com or `brew install ollama`). Run it natively, not in Docker, so it can use the Mac GPU.
2. Pull the models:
   - `ollama pull bge-m3`
   - `ollama pull qwen2.5:7b-instruct` (if that tag is missing, use `qwen2.5:7b`; fallback `llama3.1:8b`). Put the tag you used in `.env` as `LLM_MODEL`.
3. Create `scripts/check-ollama.sh` that:
   - calls `POST $OLLAMA_URL/api/embed` with model `$EMBED_MODEL` and input `router cache full` and prints the vector length
   - calls `POST $OLLAMA_URL/api/chat` with `$LLM_MODEL`, `stream:false`, a `format` JSON schema `{category: string, confidence: number}` and the message "Classify: memory 91%, session table full, WAN no errors. Categories: Hardware, Software/resource exhaustion, Configuration, Link/upstream." and prints the JSON reply
4. Add `make check-llm` that runs the script.
5. Add a section "Local models" to `README.md`: what to pull, RAM needs, and how to switch models through `.env`.
6. Record typical timings on this machine (embedding call, chat call) in the README section. They help set timeouts later.

## Files to create

- `scripts/check-ollama.sh`, `Makefile` (new target), `README.md` (new section), `.env` (model tag)

## Checkpoint

- [ ] `ollama list` shows `bge-m3` and the chosen LLM.
- [ ] `make check-llm` prints `1024` for the embedding length.
- [ ] `make check-llm` prints valid JSON with `category` = `Software/resource exhaustion` (or close) and a numeric `confidence`.
- [ ] The same chat call answered 3 times in a row returns valid JSON every time.
- [ ] The chat call takes under 30 seconds on this machine. If not, switch to a smaller model and note it.

## Commit

`chore(llm): local ollama models and smoke test (step 03)`
