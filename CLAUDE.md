# gridflow_explorer

A local developer tool: a FastAPI backend wraps gridflow's `GridflowClient` and serves catalogued power and gas market data to a Vite React TypeScript app. One local DuckDB catalogue; no auth, no hosting, no cloud. `README.md` has the architecture and run commands.

**Work on `milestone/v0.4`.** Pull requests target it; only the owner merges to `main`.

## Commands

Backend, from `backend/`:

```bash
uv sync --extra dev
uv run pytest -x -q
uv lock --check
uv run ruff check .
uv run uvicorn app.main:app --reload
```

Frontend, from `frontend/` (Node 22):

```bash
npm ci
npx tsc -b
npm run lint
npm run dev          # port 5173
npm run build
```

With no data: `uv run gridflow init` creates an empty catalogue, and pages read "not held". `uv run gridflow pipeline <source> <dataset>` fetches one dataset. In Git Bash, prefix screenshot runs with `MSYS_NO_PATHCONV=1`.

## Where things are

- Backend `backend/app/`: `sources_spec.py` (the hand-maintained catalogue), `sources.py` (manifest and rows route), `rows.py` (validation, latest-vintage selection, downsampling), `deps.py` (guarded client), `jobs.py` and `fetch.py` (backfill), `forecasts.py`.
- Frontend: a page is a config folder, `frontend/src/views/<source>/<family>/index.tsx`, discovered automatically. `frontend/src/views/README.md` is the page contract; read it before adding or changing a page. Shared code is in `views/_template`, `views/_data` and `src/design`.
- `frontend/DESIGN.md` is the locked design. `NEEDS.md` files under `views/` list open gaps in the shared template.
- gridflow is a pinned git dependency in `backend/pyproject.toml`.

## Rules

- **Read gridflow's data only through `GridflowClient`.** Never use raw paths into the data root and never write to gridflow's layers from here. The catalogue DuckDB file is this repo's only write surface. Validate inputs before opening the client.
- One worker is deliberate: job state lives in the process. Row reads are capped at 4 at a time, and reads return 503 during a fetch.
- Timestamps are timezone-aware UTC end to end. Settlement-period and gas-day rules come from gridflow; do not re-derive them.
- A gap is never drawn as zero. Never guess a unit: write "unit unconfirmed".
- Chartreuse is never a data colour.
- A page does not fetch for itself and does not edit shared code.
- An `ambiguous_series` 422 is by design: the page must set a group or filter.
- No live API ingestion without the owner's explicit yes.

## Process

A branch and a pull request per change; conventional commits. Finish by showing the command that proves the change and its output. `.planning/`, if present locally, is history from an older workflow, not instructions.
