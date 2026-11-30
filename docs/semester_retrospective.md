# CFB Rank — Semester Retrospective

**Term:** Fall 2026  
**Project:** CFB Rank
**Review Date:** 2026-11-30  

---

## 1. Executive Summary

Over the Fall 2026 semester, the team designed, built, tested, security-reviewed, containerized, and prepared **CFB Rank** for production deployment on Render. What started as a local FastAPI + React rankings dashboard evolved into a full-featured college football analytics platform backed by a regression rating model, a 1,000-game seeded weekly odds engine, an on-demand head-to-head matchup simulator, a 12-team CFP Monte Carlo bracket projection pipeline using a scikit-learn neural network (`MLPClassifier`), and an interactive KaTeX methodology reference.

**End-of-Semester Snapshot (Verified Repository State):**
- **Data Coverage (`backend/cfbrank.db`):** 25 conferences, 266 teams, 1,570 games for the 2026 season (1,550 completed), 2,860 market betting lines, 3,183 weekly power-rating snapshots (Weeks 2–13), and 2,128 season projection records.
- **Automated Verification:** 12 backend pytest modules covering 270 passing test cases (fully offline, zero network or API-key dependency), plus `oxlint` and Vite production build enforcement in GitHub Actions CI.
- **Deployment & Ops:** Docker Compose hot-reload dev stack, Render Blueprint (`render.yaml`), automated twice-weekly CFBD ingestion workflow (`.github/workflows/refresh-rankings.yml`), OWASP Top 10 security review, and a documented AI-assisted refactor of the weekly-odds router.

---

## 2. Semester Milestone Timeline

Based on repository artifacts and dated documentation:

- **Through Late October (Oct 29):** Core backend models, regression engine (`ranking.py`), shared score simulator (`simulation.py`), 12-team CFP simulation pipeline (`season_simulation.py`, `playoff.py`, `playoff_bracket.py`, `conference_championships.py`), React 19 frontend with KaTeX methodology page, Playwright viewport spec, and `refresh-rankings.yml` workflow completed.
- **Early November (Nov 2–3):** Completed formal OWASP Top 10 security review (`docs/secuirty/OWASP-Top-10-Review.md`), immediately added per-client rate limiting to `POST /api/matchup/simulate` with updated pytest coverage, and containerized both services with `docker-compose.yml` and multi-stage Dockerfiles.
- **Mid-November (Nov 16):** Added `render.yaml` Blueprint for Render deployment, hardened CORS in `main.py` (`CORS_ORIGINS` env var, restricted `GET`/`POST` methods and `Content-Type` header), and shipped conference filtering on the Rankings table.
- **Late November (Nov 29):** Added GitHub Actions CI (`ci.yml`) and `requirements-dev.txt`, wrote `AGENTS.md`, refreshed `backend/cfbrank.db` through Week 13, and executed a disclosed AI-assisted refactor of `backend/app/routers/odds.py` (`docs/ai-assisted-refactor.md`), expanding the backend suite from 264 to 270 passing tests.

---

## 3. What Went Well

1. **Clean Separation of Modeling Logic from HTTP & CLI Layers:** Keeping regression, score simulation, conference tiebreakers, and CFP bracket logic in pure Python modules under `backend/app/` made the core analytics deterministic and fast to test—yielding 270 offline tests that run in roughly one minute without touching the network or CFBD quota.
2. **Deterministic, Reproducible Simulation Design:** Seeding weekly odds from each game's ID eliminated flickering probabilities across page reloads while isolating the playoff bracket's random stream (`--seed`) so adding bracket rounds never perturbed existing season-projection numbers.
3. **Disciplined Engineering Guardrails:** Introducing `AGENTS.md`, protected-`main` squash-merge conventions, and `.github/workflows/ci.yml` established clear, enforceable quality gates (`pytest --cov=app`, `oxlint`, `vite build`) for both human teammates and AI coding assistants.
4. **Proactive Security & Refactoring Rigor:** The Nov 2 OWASP review surfaced concrete hardening gaps rather than abstract checklists, leading directly to matchup rate limiting, environment-driven CORS, and Render proxy-header configuration. Likewise, the Nov 29 AI-assisted refactor of `get_weekly_odds` demonstrated high rigor—adding a characterization test before changing code, running golden-response comparisons against `cfbrank.db`, verifying query counts, and mutation-testing the new unit tests.
5. **Respect for Free-Tier Constraints:** Designing `ingest_games.py` and `ingest_lines.py` as single-request batch pulls (~70 calls/season out of CFBD's 1,000 calls/month limit) and ensuring the FastAPI server never calls external APIs kept hosting and data costs at zero while protecting runtime reliability.

---

## 4. What Could Be Improved

1. **Secret Hygiene Slip Early in the Semester:** Committing a live `CFBD_API_KEY` into `backend/.env.example` (commits `579ac91` and `eabca17`) created the project's only Critical security finding. Furthermore, no sanitized `.env.example` template is currently committed to guide new contributors safely.
2. **Operational Friction with Committed SQLite & Refresh PRs:** Storing `backend/cfbrank.db` directly in Git simplified zero-cost deployment, but introduces binary merge conflicts whenever parallel work touches the database. In addition, `refresh-rankings.yml` uses the default `GITHUB_TOKEN`, preventing `ci.yml` from running automatically on refresh PRs, and omits `scripts.simulate_season` so playoff odds still require manual execution.
3. **Documentation & Tracking Drift:** Several project docs lagged behind November engineering work—`docs/Backlog.md` never marked US-02 as Done or recorded partial progress on US-05/US-06, `README.md` stayed at its Oct 29 state (missing Docker, Render, CI, matchup simulator, and conference filter), `docs/cross-viewport-testing.md` left its results and defects tables blank, and the security folder was misnamed `docs/secuirty/`.
4. **Deferred Security & Operational Hardening:** Four medium-severity items from the Nov 2 OWASP review remain open at semester's end: structured `logging` (replacing `print()` calls in `odds.py`), HTTP security headers / disabling production `/docs`, Dependabot + SHA-pinned GitHub Actions, and Alembic migrations to replace `init_db()`'s nullable-only column helper.
5. **Gaps in End-to-End & Script Verification:** While `backend/app/` is thoroughly tested, `backend/scripts/` has no automated test coverage, and Playwright screenshot baselines were never committed to run cross-viewport regression checks in CI.

---

## 5. Key Lessons Learned

- **Verify AI-Assisted Changes with Characterization Tests, Not Trust:** Treating AI output as a proposal—validated via pre-refactor characterization tests, golden JSON diffs, query-count assertions, and deliberate mutation checks—allowed safe cleanup of a 111-line endpoint without breaking existing tests or behavior.
- **Security Reviews Pay Off Most When Done Mid-Semester, Not at Handoff:** Running the OWASP review on Nov 2 left nearly a full month to fix rate limiting, CORS, and Render proxy headers before final delivery, rather than discovering them during final grading.
- **Automate the Whole Pipeline or Document the Seam:** Automating 80% of the weekly refresh (games, lines, ratings) while leaving `simulate_season` manual and refresh PRs blocked on CI creates a subtle "half-automated" trap where stale data looks fresh.
- **Update Process Docs as Part of the Definition of Done:** Treating `README.md`, `Backlog.md`, and QA logs as part of every feature PR—not end-of-semester cleanup—prevents drift and makes onboarding effortless.