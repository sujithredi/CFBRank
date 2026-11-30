# CFB Rank — Risk Register & Maintenance/Support Plan

**Last Updated:** 2026-11-30  
**Scope:** CFB Rank FastAPI backend (`backend/`), React/Vite frontend (`frontend/`), SQLite data store (`backend/cfbrank.db`), GitHub Actions automation (`.github/workflows/`), and Render production deployment (`render.yaml`).

---

## 1. Risk Scoring Framework

Each risk is rated on **Likelihood** and **Impact** (`Low`, `Medium`, `High`, `Critical`) to derive overall priority:

| Rating | Likelihood Definition | Impact Definition |
| --- | --- | --- |
| **Critical** | Already occurred or imminent | Secret compromise, full outage, or unrecoverable data corruption |
| **High** | Likely within a single season | Stale rankings/projections, blocked releases, or broken core user flow |
| **Medium** | Possible over 1–2 seasons | Degraded performance, blind spots in monitoring, or elevated maintenance effort |
| **Low** | Unlikely / isolated | Minor developer friction or cosmetic inconsistency |

---

## 2. Project Risk Register

| ID | Category | Risk Description | Likelihood | Impact | Status | Mitigation & Remediation Plan | Owner |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **R-01** | Security (OWASP A02) | **Exposed `CFBD_API_KEY` in Git history:** The 2026-11-02 security review found the live 64-character key committed in `backend/.env.example` at commits `579ac91` and `eabca17` on `github.com/sujithredi/CFBRank`. | Critical | Critical | **Open (Action Required)** | Rotate the CFBD API key immediately; commit a sanitized `.env.example` with placeholder values; update the GitHub Actions secret and local `.env` files; optionally scrub history with `git filter-repo`. | `[Project Maintainer]` |
| **R-02** | Data Freshness | **Season projections excluded from automated refresh:** `.github/workflows/refresh-rankings.yml` runs `ingest_games`, `ingest_lines`, and `compute_rankings`, but does **not** run `scripts.simulate_season`. Playoff and championship percentages become stale after each week's games. | High | High | **Open** | Either add a bounded `scripts.simulate_season` step to `refresh-rankings.yml` (measuring runtime against the workflow timeout) or enforce a weekly Sunday-evening manual run checklist item before merging the refresh PR. | `[Data / Pipeline Owner]` |
| **R-03** | CI / Release Pipeline | **Refresh PRs do not trigger CI checks:** `refresh-rankings.yml` opens PRs with the default `GITHUB_TOKEN`, which suppresses `ci.yml` runs by GitHub design. Required status checks on `main` will hang indefinitely on automated refresh PRs. | High | Medium | **Open** | Switch PR creation in `refresh-rankings.yml` to a fine-grained PAT or GitHub App token stored in repository secrets, or document the close-and-reopen workaround in the weekly merge runbook. | `[DevOps / Repo Admin]` |
| **R-04** | Data Integrity / VCS | **Committed binary SQLite database (`backend/cfbrank.db`, ~1.2 MB):** Any concurrent edits to `cfbrank.db` across feature branches and `automated/refresh-rankings` cause unresolvable binary merge conflicts; local experiments can accidentally overwrite production data. | High | High | **Partially Mitigated** | Never modify `cfbrank.db` in feature PRs (enforced by review and `AGENTS.md`). Long-term: migrate to managed PostgreSQL (e.g., Render Postgres) or external object storage / artifact pipeline so application code and live data deploy independently. | `[Backend Maintainer]` |
| **R-05** | Security (OWASP A05) | **Missing HTTP security headers & open API docs in production:** `backend/app/main.py` does not emit `Content-Security-Policy`, `X-Content-Type-Options`, or `Referrer-Policy` headers, and `/docs` + `/openapi.json` remain publicly enabled in production. | Medium | Medium | **Open** | Add lightweight security-headers middleware (or Render response-header rules) and gate `docs_url`/`openapi_url` behind an environment flag (e.g., `ENABLE_API_DOCS=false` in `render.yaml`). | `[Backend Maintainer]` |
| **R-06** | Observability (OWASP A09) | **No structured logging or alerting:** Backend diagnostics consist of three `print()` calls in `backend/app/routers/odds.py`. Rate-limit rejections (`429`), validation errors (`422`), and unhandled `5xx` errors are not logged with client IP or request context. | Medium | Medium | **Open** | Replace `print()` with Python's `logging` module (JSON or structured format), log `429` rejections in `ratelimit.py` with client IP, enable Uvicorn access logs in Render, and configure uptime monitoring against `GET /health`. | `[Backend Maintainer]` |
| **R-07** | Availability / Hosting | **Render free-tier constraints & in-memory state:** Free-tier services spin down after inactivity (causing cold-start latency). Both `_simulation_cache` (`odds.py`) and per-client `RateLimiter` buckets (`ratelimit.py`) live in process memory—restarts clear them, and horizontal scaling would split rate-limit counts. | High | Medium | **Accepted (Free Tier)** | Document cold-start expectations for users; keep `--proxy-headers` enabled in `render.yaml` so visitor IPs stay distinct. If traffic grows beyond a single free instance, upgrade Render tier and move rate limiting/caching to Redis or a CDN/WAF. | `[DevOps / Repo Admin]` |
| **R-08** | Supply Chain (OWASP A06, A08) | **Unpinned GitHub Actions & no automated vulnerability scanning:** Workflows reference mutable major tags (`actions/checkout@v4`, `setup-python@v5`, `setup-node@v4`), no `.github/dependabot.yml` exists, and CI does not run `pip-audit` or `npm audit`. | Medium | Medium | **Open** | Pin GitHub Actions to full commit SHAs, add `.github/dependabot.yml` covering `pip`, `npm`, and `github-actions`, and run monthly `pip-audit -r backend/requirements.txt` and `npm audit`. | `[DevOps / Repo Admin]` |
| **R-09** | Schema Evolution | **No database migration framework:** `database.py`'s `init_db()` / `_add_missing_columns()` only creates missing tables and adds nullable columns. Renaming columns, adding `NOT NULL` constraints, or backfilling data requires manual SQLite surgery. | Medium | Medium | **Open** | Adopt **Alembic** before the next non-additive schema change; always test migrations against a backup copy of `cfbrank.db` before committing. | `[Backend Maintainer]` |
| **R-10** | External API Dependency | **CFBD API quota exhaustion or breaking schema changes:** Free tier is capped at ~1,000 calls/month (~70 calls/season currently). Repeated manual `workflow_dispatch` runs, accidental per-team loops, or upstream CFBD JSON changes could break ingestion. | Low | High | **Partially Mitigated** | Preserve the 1-call-per-script batch design (`ingest_games`, `ingest_lines`), never call CFBD from FastAPI request handlers, keep the 30-second HTTP timeout, and validate required response keys with clear error messages during ingestion. | `[Data / Pipeline Owner]` |
| **R-11** | Test Coverage & QA | **Untested CLI scripts & missing visual baselines:** `backend/scripts/` has zero automated tests, and Playwright visual-regression baselines (`frontend/e2e/viewports.spec.js`) are not committed; `docs/cross-viewport-testing.md` results/defects tables remain blank. | Medium | Medium | **Open** | Keep business logic inside `backend/app/` (where 270 tests run offline) and add smoke tests for CLI scripts against an in-memory SQLite DB. Commit Playwright Linux baselines and run viewport checks before each release. | `[QA / Frontend Maintainer]` |
| **R-12** | Modeling & Domain Rules | **Small CFP training set & rule drift:** `playoff.py`'s `MLPClassifier` trains on 135 historical team-seasons (`backend/data/playoff_data.csv`), and `playoff_bracket.py` seeds by overall rating rather than CFP committee rankings. Future CFP expansion or conference realignment will invalidate hardcoded constants. | Medium | Medium | **Accepted / Monitor** | Append each completed season's verified playoff outcomes to `playoff_data.csv` annually; review `playoff.py` constants, `TWELVE_TEAM_BRACKET`, and `conferences.csv` every August before Week 0. | `[Modeling Owner]` |
| **R-13** | Code & Repo Hygiene | **Minor technical debt:** Duplicated `_env_int` and rate-limiter wiring between `odds.py` and `matchup.py` (deferred in `docs/ai-assisted-refactor.md`), mixed CRLF/LF line endings, and typo in `docs/secuirty/` path. | Low | Low | **Open** | Extract shared limiter config in a dedicated refactor PR (updating monkeypatched tests deliberately), add a `.gitattributes` file to normalize line endings in a clean commit, and rename `docs/secuirty/` to `docs/security/`. | `[Backend Maintainer]` |

### Previously Identified Risks Now Remediated (Since 2026-11-02 OWASP Review)

- **Unthrottled `POST /api/matchup/simulate` (OWASP A04):** Remediated on `2026-11-02` by adding a dedicated per-client `RateLimiter` (`MATCHUP_RATE_LIMIT_PER_MINUTE`, default `30/min`) and tests in `test_matchup.py`.
- **Hardcoded local-only CORS & wildcard methods/headers (OWASP A05):** Remediated on `2026-11-16` in `backend/app/main.py` via `CORS_ORIGINS` env var and explicit `allow_methods=["GET", "POST"]` and `allow_headers=["Content-Type"]`.
- **Proxy IP masking behind Render:** Remediated on `2026-11-16` in `render.yaml` via `--proxy-headers --forwarded-allow-ips="*"`.

---

## 3. Maintenance & Support Plan

### 3.1 Recurring Maintenance Cadence

| Cadence | Tasks | Verification |
| --- | --- | --- |
| **Twice Weekly (In-Season: Sat & Sun)** | 1. Verify `.github/workflows/refresh-rankings.yml` succeeded at 13:00 UTC.<br>2. Review the generated `automated/refresh-rankings` PR (close/reopen if needed to trigger CI).<br>3. Run `python -m scripts.simulate_season --year <YEAR>` locally and push updated `cfbrank.db` if playoff projections should refresh.<br>4. Squash-merge PR and confirm Render auto-deploy succeeds. | `GET /health` returns `{"status": "ok"}`; `/api/rankings` shows updated `week` and `last_updated`; `/#/odds` renders upcoming games. |
| **Monthly** | 1. Run `pip-audit -r backend/requirements.txt` and `npm audit` in `frontend/`.<br>2. Check CFBD API monthly call consumption (stay well below 1,000 calls/month).<br>3. Review Render logs for `429` spikes, `5xx` errors, or unexpected latency. | Zero unaddressed Critical/High CVEs; monthly CFBD usage within budget. |
| **Pre-Season / Annual (July–August)** | 1. Update `backend/data/conferences.csv` and `teams.csv` for conference realignment or FBS transitions.<br>2. Append prior season's outcomes to `backend/data/playoff_data.csv`.<br>3. Verify CFP rules in `backend/app/playoff.py` and `playoff_bracket.py`; update `frontend/src/components/methodology/` and `README.md` if rules changed.<br>4. Run full Playwright cross-viewport suite across target breakpoints. | All backend tests pass (`pytest --cov=app`), `npm run lint && npm run build` pass, Playwright suite passes. |

### 3.2 Support Severity Levels & Response Targets

| Severity | Definition | Examples | Target Ack | Target Resolution |
| --- | --- | --- | --- | --- |
| **SEV-1 (Critical)** | Security incident or complete site outage | Exposed API key/secret, Render API returning `5xx` on all routes, corrupted `cfbrank.db` crashing startup | Immediate (≤ 2 hours) | ≤ 4 hours |
| **SEV-2 (High)** | Core feature broken or weekly data refresh failed | `refresh-rankings.yml` failing on Sunday morning, `/api/odds/weekly` or `/api/matchup/simulate` returning errors, CORS blocking deployed frontend | Same day (≤ 12 hours) | ≤ 24 hours |
| **SEV-3 (Medium)** | Non-blocking degradation or stale secondary data | Playoff projections 1+ week behind, mobile layout overflow on a specific viewport, single team logo missing | ≤ 2 business days | Next scheduled sprint/release |
| **SEV-4 (Low)** | Minor documentation, copy, or code hygiene issues | Typo in docs, backlog drift, non-breaking refactor | Next triage | Best effort |

### 3.3 Operational Runbooks

#### Runbook A: Secret Exposure / `CFBD_API_KEY` Rotation (SEV-1)
1. Generate a new API key in the CollegeFootballData dashboard and revoke the exposed key immediately.
2. Update `CFBD_API_KEY` in GitHub Repository Secrets (**Settings → Secrets and variables → Actions**), Render environment variables (if configured), and local developer `backend/.env` files.
3. Verify `backend/.env` is git-ignored and ensure any committed `.env.example` contains only `CFBD_API_KEY=your_cfbd_api_key_here`.
4. Confirm `GET /health` reports `"cfbd_api_key_configured": true` without printing the value.

#### Runbook B: Failed Weekly Data Refresh or Stuck Refresh PR (SEV-2)
1. Inspect the failed run in GitHub Actions (**Actions → Refresh Rankings**).
2. If failure is a transient CFBD timeout (`30s` limit), re-run the workflow **once** via `workflow_dispatch` (do not loop retries to protect API quota).
3. If the PR opened cleanly but required CI checks (`Backend tests`, `Frontend lint & build`) never started due to `GITHUB_TOKEN` restrictions, close and reopen the PR (or push an empty commit) to trigger `ci.yml`, then squash-merge once green.
4. If the CFBD response schema changed, inspect `backend/scripts/ingest_games.py` or `ingest_lines.py`, patch on a `feature/` branch with a unit test, and merge before re-running refresh.

#### Runbook C: Corrupted or Conflicting `backend/cfbrank.db` (SEV-1 / SEV-2)
1. **Immediate rollback:** Revert the offending commit on `main` (`git revert <sha>`) and push via PR to trigger Render redeploy with the last known-good database snapshot.
2. **Clean rebuild from scratch (if needed):**
   ```bash
   cd backend
   rm -f cfbrank.db
   python -m scripts.seed_conferences
   python -m scripts.seed_teams
   python -m scripts.ingest_games --year 2026
   python -m scripts.ingest_lines --year 2026
   python -m scripts.compute_rankings --year 2026
   python -m scripts.simulate_season --year 2026
   ```
3. Run `pytest` and smoke-test `/api/rankings`, `/api/odds/weekly`, and `/api/teams/1` locally before committing the rebuilt `cfbrank.db`.

#### Runbook D: Production CORS Errors or Unexpected `429` Rate Limits (SEV-2)
1. **CORS errors:** Confirm `CORS_ORIGINS` on `cfbrank-api` in Render matches the exact frontend origin (scheme + domain, no trailing slash) and `VITE_API_BASE_URL` on `cfbrank-web` uses HTTPS with no trailing slash.
2. **Widespread `429` errors:** Verify Render's start command retains `--proxy-headers --forwarded-allow-ips="*"` (otherwise all users share a single proxy IP bucket). If legitimate traffic exceeds defaults, tune `ODDS_RATE_LIMIT_PER_MINUTE` (default `60`) or `MATCHUP_RATE_LIMIT_PER_MINUTE` (default `30`) in Render environment variables and redeploy.

### 3.4 Backup, Rollback & Change Management

- **Database Backups:** Because `backend/cfbrank.db` is committed to `main` via reviewed PRs, Git commit history provides point-in-time snapshots of every weekly refresh. Before running destructive local migrations or full rebuilds, copy `backend/cfbrank.db` to a local backup outside Git.
- **Change Control:** All changes flow through `feature/<short-description>` branches with PR review by at least one teammate, passing CI (`Backend tests` + `Frontend lint & build`), and squash-merge to `main`.
- **Release Rollback:** Use Render's deployment history to roll back to the previous build immediately, followed by a `git revert` PR on `main` to keep repository state aligned with production.

### 3.5 Support Ownership Matrix

| Role | Responsibility | Assigned Contact |
| --- | --- | --- |
| **Project Lead / Maintainer** | Release sign-off, PR reviews, incident coordination, secret rotation | `[Project Lead Name / Email]` |
| **Backend & Data Maintainer** | FastAPI endpoints, SQLite/Alembic schema, CFBD ingestion & weekly refresh | `[Backend Maintainer Name / Email]` |
| **Modeling & Analytics Owner** | Rating regression, Monte Carlo simulator, CFP classifier, Methodology page | `[Modeling Owner Name / Email]` |
| **Frontend & QA Maintainer** | React UI, responsive design, Playwright viewport tests, oxlint/Vite builds | `[Frontend Maintainer Name / Email]` |
