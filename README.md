# GamesCraftersStatus
Status monitoring for GamesmanUni and its solver backends. The status page itself lives in GamesmanUni at `/uni/status`; this repo runs the checks and stores the results.

- `prober/`  probes the services every 15 minutes (as often as GitHub starts the runs) and records results
- `site/`    small backup status page for when nyc is down, published at https://gamescrafters.github.io/GamesCraftersStatus/
- `fixtures/` test data sets for both status pages (`make_fixtures.py`, `serve.py`)
- `docs/`    [plan](docs/PLAN.md), [data-format spec](docs/DATA_FORMATS.md) and [health checks reference](docs/HEALTH.md)
- `.github/workflows/`  scheduled probe and cleanup jobs, and the job that publishes `site/` to GitHub Pages
- `data` branch: the results (`current.json`, `daily.json`, `raw/`)
