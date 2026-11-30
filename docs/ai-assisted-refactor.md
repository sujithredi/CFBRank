# AI-assisted refactor: the weekly-odds endpoint

**Disclosure.** This change was planned, written and verified by an AI assistant (Claude, in a chat
session with a sandboxed copy of the repository). It is a refactor: the API's behavior is meant to be
unchanged. A human has not yet reviewed the diff (see [Review status](#review-status)).

## What was asked of the AI

One prompt, quoted exactly:

> For this repository choose one thing to refactor as an disclosed AI-assisted workflow. Include a record of what was asked of the AI and what was accepted, edited, rejected, and why. Return to me only the new or changed files.

The AI chose the target itself, which is why the candidates it turned down are recorded below.

## What changed

**Target:** `get_weekly_odds` in `backend/app/routers/odds.py`. The handler was 111 lines (decorator
included) doing five jobs in one function: querying games, checking ratings, simulating, joining
market lines, and assembling the response. It is now split into three helpers and a 54-line handler
that only orchestrates:

| New helper | Job |
|---|---|
| `_upcoming_games(db, season, week, season_type)` | The query: unplayed games plus both teams, soonest first |
| `_can_simulate(rating)` | Whether a team has both an offense and a defense rating |
| `_build_game_odds(...)` | Simulation result + market line -> one `GameOdds` (rounding, margin, delta) |

Why this one: `AGENTS.md` says to keep real logic where it is testable, and the rounding, margin and
`delta` arithmetic could previously only be tested through a full HTTP request with a seeded database
and a random simulation.

Files: `backend/app/routers/odds.py` (changed), `backend/tests/test_odds.py` (6 tests added, none
edited or removed), and this file (new).

## Decision log

### Scope: candidates the AI considered

| Candidate | Decision | Why |
|---|---|---|
| Split up `get_weekly_odds` | **Accepted** | Self-contained, no public names change, and existing tests need no edits. |
| De-duplicate `_env_int` and the limiter wiring copied between `odds.py` and `matchup.py` | **Rejected (deferred)** | Real duplication, but tests monkeypatch `matchup._matchup_limiter` / `odds._odds_limiter` and call `matchup._env_int` directly. Moving them would force edits to existing tests, which removes the safety net a refactor relies on. Better as its own change. |
| Move the simulation cache and `simulate_matchup` out of the router into `app/` | **Rejected (deferred)** | Same problem: tests patch `odds.simulate_game` and read `odds._simulation_cache`. Larger change, needs deliberate test edits. |
| Break up `simulate_season` (~265 lines in `season_simulation.py`) | **Rejected** | Stochastic, 10,000 runs, and too large to verify convincingly in one change. |
| Normalize the mixed CRLF/LF endings or trailing whitespace | **Rejected** | `AGENTS.md` says to keep each file's endings; it would bury the real diff in noise. |

### Changes inside the chosen refactor

| Item | Decision | Why |
|---|---|---|
| Add a test for the "every game skipped -> placeholder rows" branch **before** refactoring | **Accepted** | Coverage showed lines 479-485 of the original were untested, and the refactor touches that path. The test was run against the *original* code first and passed, so it records existing behavior. |
| Extract the query, the rating check and the per-game builder as above | **Accepted** | |
| `_upcoming_games` return type | **Edited** | First thought was `Sequence[tuple[Game, Team, Team]]`, but SQLAlchemy `Row` objects are not tuples, so the annotation would have been wrong. Used `list[Row]`. |
| The long "no rating history yet..." comment in the loop | **Edited** | The explanation moved into the `_can_simulate` docstring where it describes the condition; the inline comment was shortened. No information dropped. |
| Whitespace-only lines (` `) in the rewritten region became empty lines | **Accepted** | Incidental, 4 lines, all inside code that was being rewritten anyway. |
| `None in (a, b)` rewritten as `x is not None and y is not None` | **Accepted** | Equivalent for these values, and clearer. Covered by a test that a rating of exactly `0.0` still counts. |
| Unit tests for `_can_simulate` and `_build_game_odds` using `SimpleNamespace` stand-ins and a scripted `SimulatedGame` | **Accepted** | They need no database and no randomness, so rounding and `delta` are now pinned exactly. |
| Putting the throwaway golden-comparison script (below) in the repo | **Rejected** | It depends on a local copy of `cfbrank.db` and is scaffolding, not a test. |
| Changing log messages, headers, response fields or query shape | **Rejected** | Out of scope for a refactor. |

## How it was verified

| Check | Result |
|---|---|
| Full backend suite before any change | 264 passed |
| Same suite after the refactor and new tests | 270 passed (264 + 6 new) |
| Existing tests edited | None. Only imports were added at the top of `test_odds.py`. |
| Golden comparison: 8 requests against a copy of the committed `cfbrank.db` (default, week 14, week 15, season-only, empty weeks, postseason, no-data season), comparing status, `Cache-Control` and full JSON before vs. after | Identical (placeholder `start_date` values, which use `now()`, were masked) |
| Query count test (`test_the_number_of_database_queries_does_not_grow...`) | Passes, so no extra queries were introduced |
| Mutation check on the new tests (3 deliberate bugs: falsy-instead-of-`None` rating check, margin from rounded points, flipped `delta` sign) | All 3 caught. The `delta` mutant was caught by a pre-existing test, the other two by new ones. |

**Not run:** the frontend lint/build and Playwright viewport tests (no frontend files changed; CI
runs lint and build). The golden comparison could not cover the "all games skipped" path on real
data, because no real week hits it; the new characterization test covers it instead.

## Review status

The accept/edit/reject calls above were made by the AI. They are its recommendations until a person
confirms them.

- [ ] Reviewer read the diff of `odds.py` (about 100 lines moved, nothing added to behavior)
- [ ] Reviewer agrees the two deferred candidates should be separate changes
- [ ] Squash-merge from a `feature/` branch per `AGENTS.md`

Suggested PR title: *Refactor weekly-odds handler into query, eligibility and builder helpers (no behavior change)*
