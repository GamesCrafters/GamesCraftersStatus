# Data formats

The contract between the prober, the cleanup job, the Uni status page and the backup page. Change it here first, then the code. What the checks mean is in [HEALTH.md](HEALTH.md).

## Conventions

- Timestamps are ISO 8601 in UTC with a trailing `Z`, e.g. `2026-10-29T19:05:12Z`.
- A day is a **UTC** calendar day, written `YYYY-MM-DD`.
- Every file has `"schemaVersion": 1`. Bump it on a breaking change; readers warn on a higher version and draw what they can.
- Status is exactly `ok`, `degraded` or `down`.
- `detail` is short plain text (at most 200 characters). It never contains response bodies, stack traces, headers or IPs. A value copied from a response must be a short lowercase word or a whole number; anything else is written as `unexpected`.

## 1. Config: `prober/config.json` (on `main`)

See [the file](../prober/config.json). It is the only place URLs, canaries and limits live.

- `timeoutMs` (60000): longest wait for an answer; over it is `down`.
- `connectTimeoutMs` (10000): longest wait to open a connection.
- `defaultDegradedMs` (30000): a right answer slower than this is `degraded`. A component can override it with `degradedMs`.
- `retryDelaySeconds` (90): wait before re-checking what was not `ok`.
- `groups` and `components`: display order is the order in the file.

`detail` strings the prober writes:

| Situation | `detail` |
|---|---|
| pass | `ok` |
| right but slow | `ok, slow (31412 ms > 30000 ms)` |
| canary mismatch | `canary mismatch: expected win/7, got lose/3`, or `got nothing` when the fields are missing |
| canary without moves | `canary returned no moves` |
| content check failed | `marker missing`, `asset not referenced`, `asset 404`, `asset empty`, `empty instructions`, `unexpected instructions`, `only 12 games`, `unexpected response` |
| HTTP error | `HTTP 502` |
| no response | the error class, e.g. `ConnectTimeout`, `ConnectionError`, `ReadTimeout after 60000 ms`; `timeout after 60000 ms` when an answer trickles in too slowly |
| bad body | `invalid JSON` |
| bug in the prober | `check failed: <ErrorClass>` (the other checks still run) |

## 2. Raw run file: `raw/YYYY-MM-DD/HHMMSS.json` (on `data`)

One per run, named by the run's UTC start time. Deleted after 30 days.

```json
{
  "schemaVersion": 1,
  "startedAt": "2026-10-29T19:05:12Z",
  "components": {
    "api":            { "status": "ok",   "latencyMs": 305,  "httpStatus": 200,  "detail": "ok" },
    "solver-puzzles": { "status": "ok",   "latencyMs": 120,  "httpStatus": 200,  "detail": "ok",
                        "retried": true, "firstStatus": "down" },
    "solver-py":      { "status": "down", "latencyMs": null, "httpStatus": null, "detail": "ReadTimeout after 60000 ms",
                        "retried": true, "firstStatus": "down" }
  }
}
```

(Three of the seven components shown.)

- `status`: the run's final status. If the component was re-checked, this is the retry's result.
- `retried`, `firstStatus`: present only when the first check was not `ok`. They keep blips visible in the raw data.
- `latencyMs`, `httpStatus`, `detail`: from the check that decided `status`. `latencyMs` is `null` when there was no response; for `frontend` it is the sum of its two requests.

## 3. `current.json` (on `data`, overwritten every run)

```json
{
  "schemaVersion": 1,
  "updatedAt": "2026-10-29T19:05:15Z",
  "overall": "down",
  "groups": [
    { "id": "website", "name": "Website", "components": ["frontend"] },
    { "id": "api",     "name": "API",     "components": ["api", "instructions"] },
    { "id": "solvers", "name": "Solvers", "components": ["solver-classic", "solver-one", "solver-puzzles", "solver-py"] }
  ],
  "components": {
    "solver-puzzles": {
      "name": "GamesmanPuzzles",
      "group": "solvers",
      "status": "down",
      "since": "2026-10-29T19:05:12Z",
      "lastCheckedAt": "2026-10-29T19:05:12Z",
      "latencyMs": 95,
      "detail": "HTTP 500",
      "lastFailure": { "at": "2026-10-29T19:05:12Z", "detail": "HTTP 500" },
      "lastStateChange": { "at": "2026-10-29T19:05:12Z", "from": "ok", "to": "down" }
    }
  }
}
```

(One of the seven components shown.)

- `overall`: the worst status of any component. The pages derive "partial" or "major" outage themselves.
- `groups`: display order and membership, so the pages need no config of their own.
- `since`: when the current status began.
- `lastFailure`: the most recent check that saw `down`, or `null`. It includes first checks that passed on retry.
- `lastStateChange`: the most recent change of `status`, or `null`.

## 4. `daily.json` (on `data`)

Per component, per UTC day, counting each run's final status.

```json
{
  "schemaVersion": 1,
  "updatedAt": "2026-10-29T19:05:15Z",
  "components": {
    "api": {
      "2026-10-28": { "checks": 5, "ok": 5, "degraded": 0, "down": 0, "avgLatencyMs": 301, "p95LatencyMs": 470, "worst": "ok" },
      "2026-10-29": { "checks": 4, "ok": 2, "degraded": 1, "down": 1, "avgLatencyMs": 320, "p95LatencyMs": 610, "worst": "down" }
    }
  }
}
```

- `checks` = `ok` + `degraded` + `down`. One per run; retries do not add checks. The number varies by day because GitHub starts only some scheduled runs.
- **No data:** a missing day or `checks: 0` is drawn gray and never counted as down.
- `worst` sets the bar color: red if any `down`, else yellow if any `degraded`, else green.
- **Uptime** over a window = `(ok + degraded) / checks`, summed over the days that have data.
- Latency numbers ignore checks with no response.
- Every run rebuilds **today's** entry from today's raw files, so a failed run heals on the next one. Past days are never rewritten.

## 5. Health endpoints on nyc

Not deployed yet (as of 2026-12-04). The prober does not need them.

**UWAPI `GET /universal/v1/health/`**: always HTTP 200, cached 30 s.

```json
{
  "schemaVersion": 1,
  "generatedAt": "2026-10-29T19:05:12Z",
  "cached": false,
  "components": {
    "solver-classic": { "status": "ok",   "latencyMs": 142,  "detail": "canary ok" },
    "solver-puzzles": { "status": "down", "latencyMs": 95,   "detail": "canary returned no data" },
    "solver-py":      { "status": "down", "latencyMs": null, "detail": "solver unreachable: ConnectionError" }
  }
}
```

- `status` is `ok` or `down`. `latencyMs` covers the liveness ping plus the canary.
- `detail`: `canary ok`, `canary mismatch: expected <v>/<r>, got <v>/<r>` (or `got nothing`), `canary returned no data`, `canary returned no moves`, `solver unreachable: <ErrorClass>`, `timeout after 50000 ms`, `check failed: <ErrorClass>`, `canary <game>/<variant> is not registered`.

**Solver `GET /health`**: always HTTP 200.

```json
{ "status": "ok", "uptimeSeconds": 86400, "rssMb": 42.1, "timestamp": "2026-10-29T19:05:12Z" }
```

GamesmanClassic adds `"gameProcesses": 3`, the game processes currently running (they start on demand and exit when idle).

## Who writes what

| File | Written by | When |
|---|---|---|
| `raw/.../HHMMSS.json`, `current.json`, today's entry of `daily.json` | `probe` workflow | every run |
| deletion of raw days older than 30 | `cleanup` workflow | daily |

The two workflows share one `concurrency` group, so they never push at the same time. A rejected push is rebased and retried (3 attempts). If the rebase conflicts, the run fails instead of overwriting, and the next run repairs today's numbers. The git steps are in `.github/scripts/data-branch.sh`.
