# GamesCraftersStatus

Status monitoring for GamesmanUni, the Universal Web API (UWAPI) and the four solvers.

- **Status page:** https://nyc.cs.berkeley.edu/uni/status (code lives in GamesmanUni)
- **Backup page**, for when nyc is down: https://gamescrafters.github.io/GamesCraftersStatus/
- **Latest results:** [`current.json`](https://raw.githubusercontent.com/GamesCrafters/GamesCraftersStatus/data/current.json) on the `data` branch

A GitHub Actions job checks each service through its public URL, the way a user reaches it, and commits the results as JSON to the `data` branch. Both pages read those files. Nothing runs on nyc.

## What is where

- `prober/`: the checks and their config ([README](prober/README.md))
- `.github/workflows/`: `probe` (scheduled every 15 minutes), `cleanup` (daily), `pages` (publishes `site/`)
- `site/`: the backup page, one HTML file
- `fixtures/`: test data for both pages (`make_fixtures.py`, `serve.py`)
- `data` branch: the results (`current.json`, `daily.json`, `raw/`)

## Docs

- [docs/HEALTH.md](docs/HEALTH.md): what is checked, what ok, degraded and down mean, how to change or debug a check
- [docs/DATA_FORMATS.md](docs/DATA_FORMATS.md): the JSON files and the health endpoint responses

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

## Operations

- **`probe`:** scheduled every 15 minutes (`7,22,37,52 * * * *`) and runnable by hand. GitHub starts only some scheduled runs: on the earlier hourly schedule it started about 3 a day (Oct 30 to Dec 3). A run takes about 2 s, or about 4 minutes when nyc is unreachable.
- **`cleanup`:** daily at 03:17 UTC; deletes raw files older than 30 days.
- **`pages`:** publishes the backup page.
- **Cost:** none. The repo is public, so Actions minutes are free.
- **Load on nyc:** 8 small requests per run.
- **Scheduled workflows can be disabled by GitHub** after 60 days without repository activity. Whether the data commits count as activity is not verified.
- **Privacy:** the repo, its logs and its data are public. Store only status, latency, HTTP code and short fixed details.

## Run a check now

Actions → **probe** → **Run workflow**. GitHub starts only some of the scheduled runs, so do this when the page says its data may be stale.
