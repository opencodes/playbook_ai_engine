# Step 01: Repository skeleton and tooling

> Cursor: read `00-overview.md` first. Do only this step.

## Goal

Create the empty monorepo structure, shared config files and a Makefile, so every later step has a fixed place to put its work.

## Before you start

- Installed on the machine: Git, Docker Desktop, Node.js 20+, npm, Python 3.11+, `make`.
- The repo folder may already hold design docs (`*.md`, `requirement`). Move them into `docs/design/` and keep them.

## Tasks

1. Run `git init` if the folder is not a git repo yet.
2. Create the folder tree from the overview's "Repository layout". Put a `.gitkeep` in empty folders.
3. Move existing design markdown files and `requirement` into `docs/design/`.
4. Create `.env.example` with exactly the variables listed in the overview. Copy it to `.env`. Add `.env` to `.gitignore`.
5. Create `.gitignore` covering Node (`node_modules`, `dist`), Python (`.venv`, `__pycache__`, `.pytest_cache`), `.env`, OS files and Docker volumes.
6. Create `.editorconfig` (2 spaces for TS/JSON/YAML, 4 for Python, LF line endings).
7. Create a `Makefile` with these targets. Targets that depend on later steps should print `not implemented yet (step NN)` for now:
   - `make up` and `make down`: docker compose up -d and down
   - `make migrate` (step 02)
   - `make ingest` (step 05)
   - `make dev-rag`, `make dev-sim`, `make dev-core`, `make dev-ui` (steps 05, 07, 08, 17)
   - `make test` (runs all test suites that exist)
   - `make e2e` (step 18)
8. Create an empty `docker-compose.yml` with `services: {}` and a comment that step 02 adds Postgres.
9. Write `README.md`: one paragraph on what FlowOps is, the stack table from the overview, and "How to run" listing the make targets.

## Files to create

- `.gitignore`, `.editorconfig`, `.env.example`, `.env` (not committed), `Makefile`, `docker-compose.yml`, `README.md`
- Folder tree with `.gitkeep` files
- `docs/design/` with the moved files

## Checkpoint

- [ ] `git status` shows the new files and no `.env`.
- [ ] `make up` runs without error (compose has no services yet, so nothing starts).
- [ ] `make migrate` prints `not implemented yet (step 02)`.
- [ ] `tree -L 2` (or `find . -maxdepth 2`) matches the layout in the overview.
- [ ] `docs/design/` holds the design files that were in the root.

## Commit

`chore: repo skeleton, env, makefile (step 01)`
