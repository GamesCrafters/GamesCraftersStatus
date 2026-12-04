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
- [docs/PLAN.md](docs/PLAN.md): design, operations and what comes next

## Run a check now

Actions → **probe** → **Run workflow**. GitHub starts only some of the scheduled runs, so do this when the page says its data may be stale.
