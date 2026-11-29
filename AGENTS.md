# AGENTS.md

Guidance for AI coding agents working in this repository.
Keep this file short and accurate; if you change something it describes, update it.

## What this project is

CFB Rank is a college football power-rankings, weekly game-odds and season-odds web app. A Python model rates every team from CollegeFootballData (CFBD)
results; the site shows rankings, team pages, weekly odds next to market lines, a matchup
simulator, playoff/championship projections and a methodology page.

- **Backend:** Python 3.12, FastAPI, SQLAlchemy 2, pandas/numpy, scikit-learn. SQLite file `backend/cfbrank.db`.
- **Frontend:** React 19 + Vite, `react-router` (**HashRouter**, so URLs look like `/#/team/12`), plain CSS, oxlint.
- **Deploy:** Render (`render.yaml`): a Python web service for the API and a static site for the frontend.
- **Informational only.** Market odds are shown for context. The site is not a sportsbook. Keep the disclaimer.

## Repository layout

```text
backend/
  app/            FastAPI app and all model/simulation logic
    main.py         app, CORS, /health
    database.py     engine/session, init_db(), _add_missing_columns()
    models.py       SQLAlchemy tables
    schemas.py      Pydantic response models
    ranking.py      the rating model (offense/defense regression)
    rankings.py     /api/rankings router
    weekly_ratings.py, simulation.py        score simulator shared by odds + matchup
    season_simulation.py, playoff.py, playoff_bracket.py, conference_championships.py
    ratelimit.py    in-memory per-client rate limiter
    routers/        teams.py, odds.py, matchup.py
  scripts/        CLI entry points (run as modules, see below)
  data/           seed CSVs, plus playoff_data.csv (training data for the playoff classifier)
  tests/          pytest suite (conftest.py has autouse fixtures that reset caches/limiters)
frontend/
  src/pages/        one file per route
  src/components/   UI pieces; components/methodology/ renders the KaTeX methodology page
  src/api.js        every backend call lives here
  e2e/              Playwright viewport tests
docs/             Backlog, SETUP, cross-viewport testing, OWASP review (docs/secuirty/ -- sic)
.github/workflows/  ci.yml (tests + lint + build on PRs) and refresh-rankings.yml (scheduled data refresh)
```

## Commands

Run backend commands from `backend/`, frontend commands from `frontend/`.

```bash
# Backend
python -m venv .venv && source .venv/bin/activate     # Windows: .venv\Scripts\Activate.ps1
pip install -r requirements-dev.txt
uvicorn app.main:app --reload                          # http://localhost:8000  (docs at /docs)
pytest                                                 # whole suite, ~1 min
pytest --cov=app --cov-report=term-missing             # with coverage (what CI runs)

# Frontend
npm ci
npm run dev                                            # http://localhost:5173
npm run lint                                           # oxlint; must have 0 errors
npm run build                                          # must succeed

# Everything in Docker (hot reload)
docker compose up --build
```

**Before you say a change is done, run:** `pytest` in `backend/` and `npm run lint && npm run build` in `frontend/`.
These are the same checks CI runs on every pull request, and they must pass.

### Data pipeline

Scripts are modules, run from `backend/`:

```bash
python -m scripts.seed_conferences                     # once
python -m scripts.seed_teams                           # once
python -m scripts.ingest_games   --year 2026           # 1 CFBD API call
python -m scripts.ingest_lines   --year 2026           # 1 CFBD API call
python -m scripts.compute_rankings --year 2026 [--through-week N]
python -m scripts.simulate_season [--year 2026] [--sims N] [--seed S]
```

Ingest scripts need `CFBD_API_KEY` in `backend/.env`. The API server itself never calls CFBD.

### Playwright viewport tests

`npx playwright test` in `frontend/`. They need the backend running and screenshot baselines.
No baselines are committed yet, so the first run fails until you run it once with `--update-snapshots`.

## Configuration

| Variable | Where | Purpose |
|---|---|---|
| `CFBD_API_KEY` | backend `.env`, GitHub secret | CFBD key, used only by ingest scripts. **Secret.** |
| `CORS_ORIGINS` | backend | Comma-separated extra allowed origins (localhost:5173 is always allowed). |
| `DATABASE_URL` | backend | Defaults to `sqlite:///./cfbrank.db`. |
| `ODDS_RATE_LIMIT_PER_MINUTE` / `MATCHUP_RATE_LIMIT_PER_MINUTE` | backend | Per-client limits (defaults 60 / 30). |
| `VITE_API_BASE_URL` | frontend build | API base URL (default `http://127.0.0.1:8000`). No trailing slash. |

## Domain rules worth knowing

- Ratings are **points per game relative to an average team**. `overall = offense + defense`.
  The gap between two overall ratings is the expected neutral-field margin.
- The weekly odds and matchup simulator use offense and defense **separately**, with the shared score
  simulator in `simulation.py` and `DEFAULT_HOME_FIELD_ADVANTAGE` from `ranking.py`.
- Weekly odds are seeded from the game id, so numbers are stable between refreshes until ratings change.
  Do not add unseeded randomness to those endpoints.
- Playoff logic follows the 2026-27 12-team format. Field size, the Group of 6 and the Notre Dame rule are
  constants in `playoff.py`; the bracket is data (`TWELVE_TEAM_BRACKET`). Seeds are by overall rating, not by the network.
- If you change the model or any odds math, update the Methodology page (`frontend/src/components/methodology/`)
  and the README section that describes it.

## Gotchas

- **`backend/cfbrank.db` is committed and is the data the deployed site serves.** The refresh workflow updates it
  through a pull request. Do not commit a database you changed while experimenting locally, and expect binary
  merge conflicts if two branches touch it.
- **`simulate_season` is not part of the scheduled refresh.** The workflow only ingests games and lines and recomputes
  ratings, so the season-projection columns (Playoff %, Champ %, ...) update only when someone runs it and commits the db.
- **Schema changes:** `init_db()` only creates missing tables and adds missing *nullable* columns.
  Renames, NOT NULL columns and backfills need real migrations (Alembic is not set up yet).
- **Tests share module-level state** (the odds simulation cache and both rate limiters). If you add module-level
  caches or limiters, reset them in the autouse fixture in `backend/tests/conftest.py`.
- **`backend/scripts/` has no tests.** Keep real logic in `app/` where it is testable and keep scripts thin.
- **Frontend routing is hash-based.** Link with `<Link to="/team/1">`, not hard-coded paths, and use `/#/...` in e2e tests.
- **Line endings are mixed** (some files CRLF, some LF). Keep each file's existing endings so diffs stay small.
- **Refresh PRs don't trigger CI** because they are opened with the default `GITHUB_TOKEN`. A required check will wait on them
  until the workflow uses a personal access token or the PR is closed and reopened.

## Security rules

- Never put `CFBD_API_KEY` or any secret in code, logs, tests, fixtures, docs or the frontend bundle.
  `/health` may only report whether the key is set, never its value.
- `.env` files are git-ignored. Document new variables in the table above and in a committed `.env.example`.
- The free CFBD tier allows about 1,000 calls a month and the refresh workflow already uses ~70 a season.
  Never call CFBD from a request handler or add per-game or per-team API loops.
- Keep CORS to explicit origins and methods, and keep rate limiting on the public simulation endpoints.
- Pin new dependencies to exact versions (`requirements.txt` uses `==`; npm uses the lockfile). Do not run
  `npm install` in a way that rewrites the lockfile unless you are changing dependencies.

## Conventions

- **Git:** `main` is protected. Work on `feature/<short-description>`, open a pull request, get one teammate's
  approval, then squash-merge. Never push straight to `main`.
- **Definition of Done:** merged to `main`, tests and lint pass, checked against the user story's acceptance
  criteria in `docs/Backlog.md`, and docs updated if setup or usage changed.
- **Backend style:** type hints, short docstrings that explain *why*, Pydantic schemas for every response,
  and database access through the `get_db` dependency.
- **Tests:** every new endpoint or model change gets a pytest in `backend/tests/` named `test_<module>.py`.
  Tests must not hit the network or need `CFBD_API_KEY`.
- **Frontend style:** function components and hooks, API calls only through `src/api.js` (use `useFetch` for loading
  and error state), and layouts that work from 320px wide to desktop with no page-level horizontal scroll.
- **Accessibility:** semantic HTML, keyboard-navigable controls, and sufficient color contrast.
- **Attribution:** keep CollegeFootballData credited as the data source.