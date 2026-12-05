# API features

Commands below were run against production (`--base https://mis-servicios-api.onilabs-dev.workers.dev`) on 2026-11-23, with the Worker's gates `PUBLIC_MAP_ENABLED=true`, the others `false`. Since 2026-12-05 `INTAKE_ENABLED` and `RETENTION_WORKER_ENABLED` are `true` too; `ALERT_DISPATCH_ENABLED` stays `false` until the Telegram secrets are set. Without `--base` they call `http://127.0.0.1:8787` (wrangler dev); if nothing listens there the command exits 1 with `did not answer (ECONNREFUSED)  ->  start the Worker (...)`.

## Health

| Input | Observed output | Exit |
|---|---|---|
| `node scripts/control.mjs health --base <prod>` | `ok  health <prod> -> 200 {"status":"ok"}` | 0 |
| `node scripts/control.mjs health` with no Worker on 8787 | `FAIL http://127.0.0.1:8787 did not answer (ECONNREFUSED)  ->  start the Worker (npm run db:migrate:local -w @mis-servicios/worker && npm run dev -w @mis-servicios/worker) or pass --base <url>` | 1 |

Health never queries the database, so it stays green when both data routes fail. Always check `zones` too.

## Approved zones

| Input | Observed output | Exit |
|---|---|---|
| `node scripts/control.mjs zones --base <prod>` | `ok  zones <prod>: 10 approved (brena, cercado-de-lima, jesus-maria, lince, magdalena-del-mar, rimac, san-borja, san-isidro, san-juan-de-lurigancho, san-martin-de-porres)` | 0 |
| `... zones --json` | JSON with `ok`, `base`, `status`, `count: 10`, `slugs` | 0 |

Edge cases: an empty list means the D1 migrations did not run (`npm run db:migrate:local -w @mis-servicios/worker`; migration 0002 inserts the zones); a 500 means the Worker cannot reach D1.

## Zone notice

| Input | Observed output | Exit |
|---|---|---|
| `notice lince --base <prod>` | `ok  notice lince: Aviso comunitario de cortes — Lince` | 0 |
| `notice nowhere --base <prod>` | `FAIL notice nowhere -> HTTP 404  ->  404 means the zone is unknown or not approved: list the slugs with: zones` | 1 |
| `notice` (no slug) | `FAIL no zone slug  ->  pass one, e.g. notice lince (list them with: zones)` | 1 |

## Public cells

| Input | Observed output | Exit |
|---|---|---|
| `cells --service water --base <prod>` | `ok  cells <prod>: 0 cell(s) (empty: map gate off, no zones, or nobody reported)` (nobody has reported yet in production) | 0 |
| `cells --service water --provider claro --base <prod>` | same, 0 cells | 0 |
| `cells --service gas --base <prod>` | same, 0 cells (an unsupported service gives an empty list, not an error) | 0 |

To see a non-empty list, run `npm run dev -w @mis-servicios/worker -- --var INTAKE_ENABLED:true --var RETENTION_WORKER_ENABLED:true --var PUBLIC_MAP_ENABLED:true --var DEVICE_TOKEN_SECRET:<anything>` (`H3_RESOLUTION` is 9 in `wrangler.jsonc`) and run `report` three times without `--device` (each run gets its own signed id) for an outage in the same zone (episode quorum is 3 devices in 60 minutes).

## Submit report (writes)

`report` is the only command that writes. Run it with `--dry-run` first.

| Input | Observed output | Exit |
|---|---|---|
| `report --lat -12.082 --lng -77.045 --dry-run --base <prod>` | `ok  dry run: would POST <prod>/v1/reports` followed by the JSON body (`submissionId`, `deviceId`, `services: ["water"]`, `providers: {"water":"sedapal"}`, `status: "outage"`, coordinates) | 0 |
| `report --dry-run` (no coordinates) | `FAIL --lat and --lng are required numbers  ->  e.g. report --lat -12.082 --lng -77.045 --dry-run (a point inside an approved zone)` | 1 |
| `report --lat 1 --lng 1 --status nope --dry-run` | `FAIL --status must be outage or restored, got "nope"  ->  pass --status outage\|restored` | 1 |

Real sends (not run against production, which has intake off): 201 `accepted` on success; `503 intake_paused` when intake is off; `422 outside_pilot_zone` when the point is outside every approved zone; `400 report_unavailable` for an invalid body or missing server configuration; `409 already_reported` when the same device reports the same service and status within one hour; `401 device_invalid` when `deviceId` is missing, a bare UUID or not signed by the Worker; `429 rate_limited` after five reports per hour from one signed device or 60 from one IP, with a `Retry-After` header and `retryAfterSeconds` (same value) in the JSON body; `413` above 10 kB.
`POST /v1/device` returns `201 {"deviceId": "<uuid>.<signature>"}`, the only kind of id `/v1/reports` accepts; 60 per hour per IP, then `429 rate_limited`; `503 service_unavailable` on `/v1/device` and `/v1/reports` when `DEVICE_TOKEN_SECRET` is missing (`/health` and the read routes still answer 200), and on every route when the `GLOBAL_LIMITER` binding is missing: the limiter fails closed, and its object names and the stored request hashes are HMAC-SHA256 keyed with the secret. Limits are set with `REPORT_RATE_LIMIT_MAX` (per IP, 60), `DEVICE_REPORT_RATE_LIMIT_MAX` (per device, 5) and `DEVICE_ISSUE_RATE_LIMIT_MAX` (issuing, 60), each with a `_WINDOW_MS` twin (3600000). Without `--device`, a real `report` send first asks `POST /v1/device` for a fresh signed id (the dry run shows the placeholder `<issued by POST /v1/device>`); `--device` must be a signed id or the send answers `401 device_invalid`.
Every service needs a provider from its catalog (water `sedapal`, electricity `luz_del_sur` or `pluz`, internet `movistar`, `claro`, `win`, `wow`, `mifibra`, or `other`).
