# Health checks

What is checked, what the statuses mean, and how to change or debug a check. File and response formats are in [DATA_FORMATS.md](DATA_FORMATS.md).

## The idea

A service is healthy when it **returns the right answer**, not when its process is alive. A solver can be running while its data is missing, and UWAPI turns backend errors into normal-looking replies, so an HTTP 200 proves nothing. Every check therefore asks a question whose answer is known.

## Three layers

```
 Prober (GitHub Actions, outside nyc)                   "does it work for a user?"
    website, API, instructions, 4 solver canaries, all through public URLs
        │ HTTPS
        ▼
 UWAPI  GET /universal/v1/health/   (on nyc)            "which solver is broken, and why?"
    per solver: liveness ping, then the canary through the provider code
        │ localhost
        ▼
 Solver GET /health   (Classic :8083, One :8084, Puzzles :9001, Py :9004)   "is the process up?"
```

Only the prober is needed for the status page, and it is the only layer running today. The two layers on nyc are written but not deployed yet (as of 2026-12-04). They add failure reasons: from outside, a dead solver and unreadable data look the same.

## What the prober checks

Exact URLs, canaries and limits are in [`prober/config.json`](../prober/config.json), the only place they live.

| id | Name | Passes when |
|---|---|---|
| `frontend` | GamesmanUni | `/uni/` is 200 and contains `<title>GamesmanUni</title>` and `id="app"`, and the main script it references is 200 |
| `api` | Universal Web API | `/universal/v1/` is 200 and lists at least 50 games |
| `instructions` | Game instructions | the instructions for `0to10by1or2` start with `# 0 to 10 by 1 or 2` (UWAPI returns `""` on failure) |
| `solver-classic` | GamesmanClassic | canary `0to10by1or2/regular`, position `1_0`: win, remoteness 7 |
| `solver-one` | GamesmanOne | canary `quixo/3x3`, position `1_---------`: win, remoteness 7 |
| `solver-puzzles` | GamesmanPuzzles | canary `sevenpennies/regular`, position `00000000_9`: win, remoteness 14 |
| `solver-py` | GamesmanPy | canary `stormyseas/beg1`, position `oowowwwowowwwooowrwowpwwRwwoPwwwowo7`: win, remoteness 3 |

A canary passes when `positionValue` and `remoteness` match and `moves` is not empty. Ids never change. Not monitored: Lichess, and games UWAPI computes itself (Nim, Kayles, ...).

## Statuses

| Status | Meaning |
|---|---|
| `ok` | right answer in under 30 s |
| `degraded` | right answer, slower than 30 s |
| `down` | wrong answer, error, no reply within 60 s, or no connection within 10 s |

- The limits are loose on purpose: with a handful of users we care whether it works, not how fast. 60 s is also the limit real requests get in UWAPI, so `down` means a user would have failed too. Normal answers take under a second.
- **Retry:** anything not `ok` is checked again 90 s later in the same run, and the second result is what gets recorded. One blip never reaches the page.
- **No data is never down.** Runs GitHub skips show as gray and are left out of uptime.
- Checks run one at a time; in parallel they slow each other down and distort the latency numbers.
- The page's headline is derived from the components: "Major outage" when the website or the API is down, or all four solvers are; "Partial outage" for anything less.

## Changing a check

- **Canaries live in two places** and must change together: `prober/config.json` here and `CANARIES` in UWAPI's `health.py`. Change them when a canary game is removed, renamed or re-solved on purpose. Query the live API by hand first and check the new answer makes sense.
- **Exact-text checks:** if the site's `<title>` or the first line of the `0to10by1or2` instructions changes, update `markers` or `startsWith` in the config. Until then the page shows a false outage.
- **Limits:** `defaultDegradedMs` and `timeoutMs` in the config. A component can set its own `degradedMs`.

## UWAPI `GET /health/`

Code: `health.py` in GamesCraftersUWAPI; tests in `tests/test_health.py`.

For each solver, in parallel: ping the solver's `/health` (any HTTP reply counts as alive), then run the canary through the same provider code the public positions route uses.

- Always HTTP 200. It reports on other services, so read `status` per solver.
- Reports only `ok` or `down`; the prober decides `degraded`.
- Cached for 30 s behind a lock, so many callers cause one round of checks.
- Limits: 40 s for the ping, 50 s for a solver's whole check. That is 10 s tighter than the prober's 60 s.
- Values from a solver are filtered before they appear in `detail`, the same way the prober does it.

## Solver `GET /health`

Liveness only: always HTTP 200 with `status: "ok"` while the process can answer. CPU and memory play no part. UWAPI calls it on localhost. Classic, Puzzles and Py are also public through nginx (`/classic/health`, `/puzzles/health`, `/py/health`).

## Troubleshooting

| You see | Likely cause | Check |
|---|---|---|
| `canary mismatch: expected win/7, got lose/3` | Wrong answer, or the game was re-solved | Query the position by hand. If the new answer is right, update the canaries. |
| `canary returned no data` | Solver errored or cannot read its data | Solver logs on nyc |
| `canary returned no moves` | Value is right but the move list is empty | Query the position by hand |
| `solver unreachable: ConnectionError` | Solver process is down | `systemctl status` for that solver on nyc |
| `ReadTimeout`, or `timeout after 50000 ms` | Solver is hung or overloaded | Solver logs, CPU, memory on nyc |
| `canary <game>/<variant> is not registered` | Canary game removed or renamed in UWAPI | Update the canaries in both places |
| `marker missing`, `unexpected instructions` | The page title or instructions text changed | Update the config |
| `ConnectTimeout` on everything | nyc is down, or unreachable from GitHub | Try from another network |
| A gray day, or "data may be stale" | GitHub skipped runs | Actions → probe → Run workflow |

By hand, from any machine:

```zsh
B=https://nyc.cs.berkeley.edu/universal/v1
curl -s "$B/0to10by1or2/regular/positions/?p=1_0"   # a canary: look for positionValue and remoteness
curl -s "$B/health/"                                 # UWAPI report, once deployed
```

On nyc: `curl -s http://localhost:8083/health` (and 8084, 9001, 9004).

## Known limits

- One canary per solver catches "this solver cannot serve data", not "game X is broken".
- GitHub starts only a few scheduled runs a day, so an outage can take hours to appear and a short one can be missed.
- From outside, "nyc is down" and "GitHub cannot reach nyc" look the same.
