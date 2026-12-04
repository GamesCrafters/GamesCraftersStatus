# Design and roadmap

Why the system is built this way, how it runs, and what comes next. The checks are described in [HEALTH.md](HEALTH.md) and the files in [DATA_FORMATS.md](DATA_FORMATS.md).

## Goal

A status page inside GamesmanUni where the team, and any curious user, can see whether the website, the API and each solver work right now, with 90 days of history, uptime, latency and the reason for the last failure. The checks run outside nyc, so an nyc outage is recorded even though nyc cannot report it.

It is not a public SLA (GitHub's scheduler is best-effort), not per-game correctness testing (one canary per solver), and not monitoring for third-party services.

## Architecture

```
 GitHub Actions (probe workflow)       nyc.cs.berkeley.edu (unchanged)
 ┌──────────────────────────┐          ┌──────────────────────────────────────────┐
 │ prober (Python)          │─ HTTPS ─▶│ nginx                                    │
 │  7 checks, retry,        │          │  ├─ /uni/           GamesmanUni           │
 │  write JSON              │          │  └─ /universal/v1/  UWAPI                 │
 └────────────┬─────────────┘          │        ├─ GamesmanClassic  :8083          │
              │ git push               │        ├─ GamesmanOne      :8084          │
              ▼                        │        ├─ GamesmanPuzzles  :9001          │
 `data` branch of this repo            │        └─ GamesmanPy       :9004          │
   current.json, daily.json, raw/      └──────────────────────────────────────────┘
              │ read by the browser from raw.githubusercontent.com
      ┌───────┴──────────────────────┐
      ▼                              ▼
 Uni status page (/uni/status)   Backup page (GitHub Pages, works when nyc is down)
```

## Decisions

| Decision | Why |
|---|---|
| The prober asks the canary questions through the public API | It tests the path a user takes (nginx, UWAPI, solver, data) and needed no change on nyc |
| The main page lives in GamesmanUni; a one-file backup page lives here | The goal is a page on the Uni site; the backup covers nyc itself being down |
| JSON files on a `data` branch, no database | Free, public, and the browser can read them directly |
| Loose limits: degraded over 30 s, down over 60 s | Few users; we care whether it works, not how fast |
| Retry inside the same run, 90 s later | Runs can be hours apart, so waiting for the next run to confirm a failure is too slow |
| Missed runs are gray, never down | A GitHub scheduling gap is not an outage |
| CPU and memory are not part of health | They measured the wrong process and said nothing about whether data can be served |
| Failure details are public, but only fixed short strings | Nothing arbitrary from a response body can end up in public data |

## The pages

**Uni status page** (GamesmanUni, `src/components/units/Status/`, live since v5.1.8 on 2026-12-04):

- Overall status as the headline, then one row per component. A row opens to show 90 daily bars (30 on phones) and details; rows that are not ok start open.
- A collapsible daily p95 latency chart on a log scale, with an "All" view.
- Reloads every 5 minutes while visible, keeps the last data if a reload fails, and warns when the data is over 12 hours old.
- Works in all themes and the four locales. Status colors are fixed, and status is never shown by color alone.

**Backup page** (`site/index.html`): the same headline, rows and daily bars in one plain HTML file, without the latency chart. The `pages` workflow publishes it when `site/` changes on `main`.

**Test data:** `python3 fixtures/make_fixtures.py && python3 fixtures/serve.py` serves sets such as an outage, a degraded day and stale data on port 8099. In Uni's `yarn dev`, pick one from the "Dev data" dropdown on the status page. Production builds ignore it.

## Operations

- **`probe`:** scheduled every 15 minutes (`7,22,37,52 * * * *`) and runnable by hand. GitHub starts only some scheduled runs: on the earlier hourly schedule it started about 3 a day (Oct 30 to Dec 3). A run takes about 2 s, or about 4 minutes when nyc is unreachable.
- **`cleanup`:** daily at 03:17 UTC; deletes raw files older than 30 days.
- **`pages`:** publishes the backup page.
- **Cost:** none. The repo is public, so Actions minutes are free.
- **Load on nyc:** 8 small requests per run.
- **Scheduled workflows can be disabled by GitHub** after 60 days without repository activity. Whether the data commits count as activity is not verified.
- **Privacy:** the repo, its logs and its data are public. Store only status, latency, HTTP code and short fixed details.

## Roadmap

Done: the prober and its workflows (live since 2026-10-30), the Uni status page, the backup page.

Next, in suggested order:

1. **Health endpoints on nyc.** Solver `/health` as liveness only, UWAPI `/health/` with the canaries, and a 60 s timeout on UWAPI's solver requests. Written and pushed (`fix/health-liveness` in the four solvers, `feature/health-endpoint` in UWAPI); they need review, merge and a restart of each service. After that the prober can read `/health/` for better failure reasons.
2. **More reliable probe runs.** The 15-minute schedule is new; measure how many runs GitHub really starts before deciding anything else.
3. **Slack alerts** on status changes, plus an alert when no run has completed for a while.
4. **Warnings inside Uni:** a status dot in the header and a note on game pages whose solver is down.
5. **Nightly run over many games** to catch broken data for single games.
6. **Incident notes** shown on the page.

## Open questions

- Which Slack channel gets the alerts, and who creates the webhook?
- Who restarts the services on nyc when the health endpoints merge?
