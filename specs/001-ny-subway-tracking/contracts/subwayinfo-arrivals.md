# Contract: subwayinfo.nyc arrivals (consumed)

External, third-party, unversioned. This file records exactly what the firmware relies on. If any **Required** item changes, the fetcher reports "no data" and logs the reason; it must never crash.

## Request

```http
GET https://subwayinfo.nyc/api/arrivals?station_id={stationId}&limit=4
Accept: application/json
```

- No auth. An optional `X-API-Key` header (raises the rate limit) is not used.
- Timeout: 10 s; one retry after 500 ms (the same policy as `CurlBusFetcherByStation`).
- Frequency: at most one request per 15 s (cache TTL), normally one per 30 s.

## Response: 200 OK

| Path | Type | Required | Used for |
|---|---|---|---|
| `stationId` | string | no | Log line only |
| `stationName` | string | no | Log line only |
| `lastUpdated` | ISO-8601 UTC | no | Log line only |
| `arrivals` | array, sorted ascending by `arrivalTime` | **yes** (may be empty) | Rows |
| `arrivals[].line` | string, e.g. `"N"`, `"6X"`, `"GS"` | **yes** | Bullet text + color |
| `arrivals[].direction` | `"N"` \| `"S"` | **yes** | Arrow |
| `arrivals[].arrivalTime` | ISO-8601 UTC, e.g. `2026-11-30T18:58:10.000Z` | **yes**\* | Minutes (R4) |
| `arrivals[].minutesAway` | integer | \*fallback | Minutes when the clock isn't synced or `arrivalTime` won't parse |
| `arrivals[].isAssigned` | bool | no | Debug log only (R3) |
| `arrivals[].headsign`, `directionLabel` | string | no | Debug log only |

\* An entry needs a usable `arrivalTime` **or** `minutesAway`; otherwise it is skipped.

Fixture: [subwayinfo-arrivals.sample.json](./subwayinfo-arrivals.sample.json). It was rebuilt from a live R16 response captured on 2026-11-30 (field names and values as observed; trimmed to 4 entries). Before the first test run, replace it with a raw `curl` capture to confirm it's byte-accurate.

## Outcomes the fetcher must map

| Condition | Fetcher result | Log |
|---|---|---|
| 200 + ≥2 valid entries | rows 0, 1 filled | `[NySubwayFetcher] R16: 4 arrivals (N 2m, R 2m)` |
| 200 + 1 valid entry | row 0 filled, row 1 `false` → no data | `…: 1 arrival` |
| 200 + 0 valid entries / empty array | both `false` | `…: no arrivals` |
| Non-200 (incl. 429 rate limit, 404) | both `false` | `…: HTTP 429` |
| Network/TLS error | both `false` | `…: HTTP -1` |
| JSON parse error / `arrivals` missing | both `false` | `…: bad JSON (<reason>)` |

All lines start with `[NySubwayFetcher]`, so `serial_monitor.py` can match them. Its existing failure flagging should be extended to this prefix.
