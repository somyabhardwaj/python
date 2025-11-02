<!-- .github/copilot-instructions.md - guidance for AI coding agents -->

This repository is a small FastAPI app scaffold. Keep instructions concise and specific to discovered patterns.

Quick pointers
- Project root: `requirement.txt` lists Python deps (note: file name is singular).
- App package: `app/` contains the runtime code. Key entry: `app/main.py` (creates FastAPI `app`).
- Common folders: `app/routers/`, `app/schemas/`, `app/models/`, `app/core/`, `app/db/`.

Architecture & intent (what I inferred)
- `app/main.py` defines the FastAPI app and docs endpoints. Routers and services are expected to live under `app/routers` and `app/core`.
- `app/core/*` appears to be the domain logic layer (prompts, story generation). Implement domain logic there rather than in routers.
- `app/schemas/*` should hold Pydantic models (this repo targets Pydantic v2 as per `requirement.txt`). Keep runtime validation and shape definitions here.
- `app/models/*` should contain DB models / ORM wrappers (if a DB is added). `app/db/` is the DB connection layer.

Developer workflows (how to run & test locally)
- Create & activate virtualenv: `python -m venv venv && source venv/bin/activate` (macOS/zsh).
- Install deps: `pip install -r requirement.txt`.
- Run server (dev): `uvicorn app.main:app --reload --port 8000` — the ASGI app object is `app` in `app/main.py`.
- HTTP API docs available at `/docs` (Swagger) and `/redoc`.

Project-specific conventions & patterns
- Use the `app` package layout. Add new APIs as `app/routers/<resource>.py` and corresponding Pydantic shapes in `app/schemas/`.
- Domain logic belongs in `app/core/` (e.g. `prompts.py`, `story_generation.py`). Keep routers thin: validation -> call core -> return response.
- Filename convention: plural folders (`routers`, `schemas`, `models`, `core`) with single-feature modules (e.g. `story.py`, `job.py`).
- Pydantic v2 patterns apply (use `pydantic.BaseModel` from v2 and `model_dump()` / `model_validate()` where needed).

Integration points & external dependencies
- No DB adapter present yet — `app/db/` is a logical location for connection code. If adding DB, expose a `get_db()` dependency to inject into routers.
- The repo uses FastAPI + Uvicorn. Keep handlers async when depending on async I/O.

Editing guidance for AI agents (do this, not that)
- Do: When adding a router, export an `APIRouter()` from `app/routers/<name>.py` and include it in `app/main.py` using `app.include_router(...)`.
- Do: Add data shapes to `app/schemas/<name>.py` and use them in endpoint signatures. Prefer explicit types (no opaque dicts).
- Do: Put business logic in `app/core/` and keep endpoints as thin glue code.
- Don't: Modify `app/main.py` to implement business logic — only wire routers, middleware, and config there.

Examples (explicit)
- Add router skeleton: create `app/routers/widgets.py` with an `APIRouter()` and endpoints, then in `app/main.py` call `app.include_router(widgets.router, prefix="/widgets")`.
- Use Pydantic v2 model: `class StoryCreate(BaseModel): title: str; content: str` and in handler `async def create_story(body: StoryCreate): return body.model_dump()`.

Notes & caveats discovered
- Many files under `app/` are currently empty — treat them as intended extension points rather than established implementations.
- There is a `venv/` folder in the workspace; prefer using the repo's virtualenv for local runs or recreate one if necessary.
- No test framework or CI detected; avoid adding large test infra changes without confirmation.

When merging with an existing `.github/copilot-instructions.md`
- Preserve any repository-specific rules. If a pre-existing file exists, merge the concrete commands and paths (e.g., ensure `uvicorn app.main:app` and `requirement.txt` are preserved).

If anything here is unclear or you want more detail (CI, DB choice, or intended public API), tell me which area to expand.
