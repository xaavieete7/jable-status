# status.json (v1)

Emergency channel of Jable's maintenance mode. The app fetches
`https://xaavieete7.github.io/jable-status/status.json?m=<epoch minute>` on start, on foreground (at most once a minute)
and every 60 s while maintenance is active. Timeout 3 s, HTTPS only, at most 2 KB, unknown fields ignored.

```json
{"v":1,"level":"off","until":null,"eta":null,"platforms":null,"max_version":null}
```

| field | type | rule |
|---|---|---|
| `v` | integer | must be `1`; anything else is ignored (= `off`) |
| `level` | `"off"` \| `"read_only"` \| `"total"` | anything else = `off` |
| `until` | ISO 8601 UTC string, e.g. `"2026-12-20T20:00:00Z"` | **required** unless `level` is `off`. Past, or more than 7 days ahead = ignored (a forgotten block can't last). |
| `eta` | ISO 8601 UTC string or `null` | expected end, shows "Volvemos hacia las {local time}". Optional. |
| `platforms` | `["ios"]`, `["android"]`, `["ios","android"]` or `null` | `null` = all |
| `max_version` | `"X.Y.Z"` or `null` | only app versions <= this are affected; `null` = all. With a build in store review, never `total` without `max_version` below the version in review. |

- No free text: the screen copy is fixed and translated inside the app.
- Fail-open: 404, timeout, invalid JSON, `v` other than 1 or a rejected field = `off`. Never persisted by the app.
- The effective level is the highest of this channel and the planned one (`public.app_maintenance`), unless the planned row has `ignore_static = true`, which makes the app ignore this file.
- Same contract as `spec-mantenimiento.md` section C, channel 2.

## Server notes
- Planned channel: `public.app_maintenance` (migration `20261214000000_backoffice_maintenance.sql`, backoffice api 21). Message length is counted in UTF-16 units, 200 per language, like the app.
- A future flags v2 migration must take backoffice api 22 or higher and a stamp after `20261214000000` (api 20 is not reserved).
