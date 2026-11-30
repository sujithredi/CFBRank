# CFB Rank

CFB Rank is a full-stack college football power-ratings, weekly game-odds, and season-projection web application built with **FastAPI**, **SQLAlchemy**, **SQLite**, and **React 19 + Vite**. A Python regression and Monte Carlo simulation pipeline rates every FBS/FCS team from CollegeFootballData (CFBD) results, compares model win probabilities and projected scores against market betting lines, simulates head-to-head matchups, and projects 12-team College Football Playoff (CFP) probabilities.

> **Informational use only:** Market spreads and moneylines are displayed for analytical context. CFB Rank is not a sportsbook and does not facilitate wagering. Game, team, conference, and betting-line data are sourced from [CollegeFootballData](https://collegefootballdata.com/).

## Features

- **Power Rankings & Conference Filtering (`/#/`):** Sortable table of team **Overall**, **Offense**, and **Defense** ratings (points per game relative to an average team), conference filter, and full-season CFP advancement probabilities (**Playoff %**, **CFP Bye %**, **Quarters %**, **Semis %**, **Final %**, **Champ %**).
- **Team Detail & Performance Trends (`/#/team/:teamId`):** Team metadata, conference affiliation, weekly rating trajectory, and season schedule results.
- **Weekly Odds vs. Market Lines (`/#/odds`):** Side-by-side comparison of 1,000-game Monte Carlo projections (win probability, projected home/away points, margin, and total) against market spreads and moneylines, highlighting model-vs-market disagreements.
- **Interactive Matchup Simulator (`/#/matchup`):** On-demand head-to-head simulation between any two rated teams for 1 to 1,000 games at neutral or home sites (`neutral`, `team_a_home`, `team_b_home`).
- **Interactive Methodology Reference (`/#/methodology`):** KaTeX-rendered mathematical documentation and figures explaining the regression model, score simulator, weekly odds engine, and CFP bracket classifier.
- **Automated Data Refresh & CI:** Scheduled GitHub Actions workflow ingests new games and lines twice weekly and opens a reviewable pull request; CI enforces backend tests with coverage, frontend linting (`oxlint`), and production builds on every PR.

## Tech Stack

| Layer | Technologies |
| --- | --- |
| **Backend** | Python 3.12, FastAPI 0.141, SQLAlchemy 2.0, Pydantic 2.13, Uvicorn, SQLite (`backend/cfbrank.db`) |
| **Modeling & Data** | pandas 3.0, NumPy 2.4, scikit-learn 1.9 (`MLPClassifier`), Requests (CFBD ingestion) |
| **Frontend** | React 19, Vite 8, React Router 7 (`HashRouter`), KaTeX 0.19, plain CSS |
| **Testing & Linting** | pytest 9, pytest-cov, httpx, oxlint, Playwright (cross-viewport E2E) |
| **Infrastructure** | Docker Compose (hot-reload dev), Render Blueprint (`render.yaml`), GitHub Actions |

## Repository Structure

```text
CFBRank/
├── .github/
│   └── workflows/
│       ├── ci.yml                     # PR & main checks: pytest + coverage, oxlint, vite build
│       └── refresh-rankings.yml       # Scheduled Sat/Sun CFBD ingest + rankings refresh PR
├── backend/
│   ├── app/
│   │   ├── main.py                    # FastAPI app, lifespan init_db(), CORS, / and /health
│   │   ├── database.py                # SQLAlchemy engine/session, init_db(), _add_missing_columns()
│   │   ├── models.py                  # ORM tables (conferences, teams, games, lines, power_ratings, season_projections)
│   │   ├── schemas.py                 # Pydantic response/request contracts
│   │   ├── ranking.py                 # Offense/defense regression model & home-field advantage
│   │   ├── rankings.py                # GET /api/rankings router
│   │   ├── weekly_ratings.py          # Weekly rating snapshot utilities
│   │   ├── simulation.py              # Shared score simulator used by odds, matchup, and season sims
│   │   ├── season_simulation.py       # Full-season Monte Carlo simulation engine
│   │   ├── conference_championships.py# Conference title game determination & tiebreakers
│   │   ├── playoff.py                 # 2026-27 12-team CFP selection logic & MLPClassifier
│   │   ├── playoff_bracket.py         # Bracket seeding (TWELVE_TEAM_BRACKET) & simulation
│   │   ├── ratelimit.py               # Bounded in-memory per-client rate limiter
│   │   └── routers/
│   │       ├── teams.py               # GET /api/teams/{team_id}
│   │       ├── odds.py                # GET /api/odds/weekly
│   │       └── matchup.py             # POST /api/matchup/simulate
│   ├── scripts/                       # CLI pipeline modules (seed, ingest, compute, simulate)
│   ├── data/                          # Seed CSVs (conferences, teams, game_scores, playoff_data)
│   ├── tests/                         # 12 pytest modules (offline, no CFBD key required)
│   ├── cfbrank.db                     # Committed SQLite database served in production
│   ├── Dockerfile
│   ├── pytest.ini
│   ├── requirements.txt               # Pinned runtime dependencies
│   └── requirements-dev.txt           # Runtime + pytest, pytest-cov, httpx
├── frontend/
│   ├── src/
│   │   ├── api.js                     # Centralized backend HTTP client
│   │   ├── useFetch.js                # Shared data-fetching hook
│   │   ├── pages/                     # Route-level pages (Rankings, TeamDetails, WeeklyOdds, Matchup, Methodology)
│   │   └── components/                # UI components & KaTeX methodology/ sections
│   ├── e2e/viewports.spec.js          # Playwright cross-viewport overflow & snapshot tests
│   ├── Dockerfile
│   ├── package.json
│   └── vite.config.js
├── docs/
│   ├── Backlog.md                     # User stories (US-01 to US-06) and priorities
│   ├── SETUP.md                       # Quick local run commands
│   ├── ai-assisted-refactor.md        # Disclosed AI-assisted refactor record (odds.py)
│   ├── cross-viewport-testing.md      # Responsive QA plan and viewport matrix
│   └── secuirty/OWASP-Top-10-Review.md# OWASP Top 10 security review
├── AGENTS.md                          # Architecture, rules, and conventions for contributors/agents
├── docker-compose.yml                 # Local full-stack Docker dev environment
└── render.yaml                        # Render Blueprint (API web service + static frontend)
```

## Quick Start

### Option A: Docker Compose (Recommended for Full-Stack Dev)

Runs both the FastAPI backend (port `8000`) and Vite frontend (port `5173`) with hot reload mounted against your local workspace and `backend/cfbrank.db`. A `backend/.env` file is optional for running the app; it is only needed when executing CFBD ingestion scripts.

```bash
docker compose up --build
```

- Frontend: `http://localhost:5173`
- API root: `http://localhost:8000`
- Interactive OpenAPI docs: `http://localhost:8000/docs`
- Health check: `http://localhost:8000/health`

Stop the stack with `docker compose down`.

### Option B: Native Local Setup

#### 1. Backend (Python 3.12+)

```bash
cd backend
python -m venv .venv
# macOS / Linux:
source .venv/bin/activate
# Windows PowerShell:
.venv\Scripts\Activate.ps1

pip install -r requirements-dev.txt
uvicorn app.main:app --reload
```

#### 2. Frontend (Node 22+)

```bash
cd frontend
npm ci
npm run dev
```

Visit `http://localhost:5173`. All frontend routes use hash-based routing (`HashRouter`), so deep links take the form `/#/team/12`, `/#/odds`, `/#/matchup`, and `/#/methodology`.

## Configuration

Create `backend/.env` locally for ingestion scripts (git-ignored; never commit secrets).

| Variable | Scope | Default | Description |
| --- | --- | --- | --- |
| `CFBD_API_KEY` | Backend (scripts only) | *(unset)* | CollegeFootballData API key used exclusively by `scripts.ingest_games` and `scripts.ingest_lines`. The FastAPI server never calls CFBD. |
| `DATABASE_URL` | Backend | `sqlite:///./cfbrank.db` | SQLAlchemy database connection string. |
| `CORS_ORIGINS` | Backend | `http://localhost:5173`, `http://127.0.0.1:5173` | Comma-separated additional allowed origins for deployed frontends (e.g., `https://cfbrank-web.onrender.com`). |
| `ODDS_RATE_LIMIT_PER_MINUTE` | Backend | `60` | Per-client requests/minute for `GET /api/odds/weekly` (`0` disables). |
| `MATCHUP_RATE_LIMIT_PER_MINUTE` | Backend | `30` | Per-client requests/minute for `POST /api/matchup/simulate` (`0` disables). |
| `VITE_API_BASE_URL` | Frontend (build-time) | `http://127.0.0.1:8000` | Public backend base URL with no trailing slash. |

## Data Pipeline

All pipeline scripts are run as Python modules from `backend/`:

```bash
# One-time reference seeding
python -m scripts.seed_conferences
python -m scripts.seed_teams

# Fetch latest season data (requires CFBD_API_KEY; 1 API call per script)
python -m scripts.ingest_games --year 2026
python -m scripts.ingest_lines --year 2026

# Recompute power ratings from local DB (no external API calls)
python -m scripts.compute_rankings --year 2026 [--through-week N]

# Run Monte Carlo season & CFP bracket projections (no external API calls)
python -m scripts.simulate_season [--year 2026] [--sims N] [--seed S]
```

### Automated Refresh Schedule

`.github/workflows/refresh-rankings.yml` runs every **Saturday and Sunday at 13:00 UTC** (and supports manual `workflow_dispatch` triggers). Each run makes exactly **2 CFBD API calls** (`ingest_games` + `ingest_lines`), recomputes ratings, and—if `backend/cfbrank.db` changed—pushes to `automated/refresh-rankings` and opens or updates a pull request into `main`.

## API Reference

| Method & Path | Rate Limit | Description |
| --- | --- | --- |
| `GET /` | None | Basic liveness message (`{"message": "CFB Rank API is running"}`). |
| `GET /health` | None | Health status and boolean `cfbd_api_key_configured` flag (never exposes the key). |
| `GET /api/rankings` | None | Latest power-rating snapshot (`season`, `week`, `last_updated`, ranked teams with offense/defense/overall ratings and season projections). |
| `GET /api/teams/{team_id}` | None | Team metadata, conference details, weekly rating history, and season game results. |
| `GET /api/odds/weekly` | 60 req/min/client | Upcoming week's games simulated 1,000 times each (deterministically seeded by `game_id`), paired with ingested market spreads and moneylines. |
| `POST /api/matchup/simulate` | 30 req/min/client | On-demand simulation of 1–1,000 games between `team_a_id` and `team_b_id` at `neutral`, `team_a_home`, or `team_b_home`. |

## Modeling & Methodology

Full derivations and interactive figures live on the in-app **Methodology** page (`/#/methodology`).

### Power Ratings (`backend/app/ranking.py`)

Each team receives three ratings expressed in **points per game relative to an average team** (`0` = league average, positive = stronger):

- **Offense:** Points scored above an average offense.
- **Defense:** Points held below an average defense (positive = better defense).
- **Overall:** `offense + defense`. The rankings sort by overall rating; the difference between two teams' overall ratings equals the expected neutral-field margin of victory.

The regression fits points scored against team offense, opponent defense, and game location (`DEFAULT_HOME_FIELD_ADVANTAGE`).

### Weekly Odds & Matchup Simulator (`backend/app/simulation.py`, `routers/odds.py`, `routers/matchup.py`)

Both `GET /api/odds/weekly` and `POST /api/matchup/simulate` use offense and defense ratings separately through the shared score simulator. Weekly odds run 1,000 simulations per upcoming game seeded from the game's ID so numbers remain stable across refreshes until ratings update. Games involving teams without offense/defense ratings yet are skipped until `scripts.compute_rankings` is run.

### 12-Team CFP & Season Projections (`season_simulation.py`, `playoff.py`, `playoff_bracket.py`)

`scripts.simulate_season` replays remaining regular-season games and conference championships thousands of times, then selects and simulates the **2026–27 12-team CFP field**:

1. **Power 4 Automatic Bids:** ACC, Big Ten, SEC, and Big 12 champions qualify automatically.
2. **Group of 6 Automatic Bid:** The highest-probability champion among American, Conference USA, Mid-American, Mountain West, Pac-12, and Sun Belt qualifies automatically.
3. **Notre Dame Rule:** Notre Dame earns an automatic bid if ranked inside the model's top 12 FBS teams.
4. **At-Large Bids:** The remaining 7 spots (or 6 if Notre Dame triggers its automatic bid) go to the highest-probability remaining FBS teams.

Selection probabilities come from a scikit-learn `MLPClassifier` trained on `backend/data/playoff_data.csv` (`playoffs`, `sos`, `wins`, `loses`) using regular-season records and opponent average overall ratings. The 12-team field is seeded **1–12 by overall rating** (standing in for committee rankings via `seed_field` in `playoff_bracket.py`). Seeds 1–4 receive first-round byes; Round 1 (`5v12`, `6v11`, `7v10`, `8v9`) is played on the higher seed's campus; quarterfinals, semifinals, and the final are neutral-site games with no re-seeding. Because every column is a share of *all* simulated seasons, full-field probabilities sum to 1200% (Playoff), 400% (Byes), 800% (Quarters), 400% (Semis), 200% (Final), and 100% (Champ).

## Testing & Quality Checks

Run these checks before opening or merging a pull request (matching `.github/workflows/ci.yml`):

```bash
# Backend unit & API tests (offline; no CFBD_API_KEY needed)
cd backend
pytest
pytest --cov=app --cov-report=term-missing

# Frontend linting & production build
cd frontend
npm run lint       # oxlint (0 errors required)
npm run build      # Vite production bundle
```

### Cross-Viewport E2E Tests (Playwright)

With the backend running locally on port `8000`:

```bash
cd frontend
npx playwright test
# First run (no visual baselines are committed yet):
npx playwright test --update-snapshots
```

See `docs/cross-viewport-testing.md` for the breakpoint matrix (320px through 1920px) and manual mobile checklist.

## Deployment (Render)

`render.yaml` defines a two-service Render Blueprint:

1. **`cfbrank-api`** (Python 3.12.8 web service, `rootDir: backend`): Installs `requirements.txt` and starts Uvicorn with `--proxy-headers --forwarded-allow-ips="*"` so the per-client rate limiter reads real visitor IPs behind Render's proxy. Configure `CORS_ORIGINS` with the deployed frontend URL.
2. **`cfbrank-web`** (Static site, `rootDir: frontend`): Builds with Node 22 (`npm ci && npm run build`) and publishes `dist/`. Configure `VITE_API_BASE_URL` with the deployed API's HTTPS URL (no trailing slash).

## Contributing & Documentation

- **Branching:** `main` is protected. Develop on `feature/<short-description>`, open a pull request, pass CI (`Backend tests` and `Frontend lint & build`), obtain one teammate approval, and squash-merge.
- **Documentation:** Update `frontend/src/components/methodology/` and this README whenever rating or simulation math changes. See `AGENTS.md` for coding standards and gotchas, and `docs/` for the backlog, security review, and testing guides.

## License & Attribution

This repository does not currently include a standalone license file. Data is provided by [CollegeFootballData](https://collegefootballdata.com/).
