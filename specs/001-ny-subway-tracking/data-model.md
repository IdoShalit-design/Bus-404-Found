# Data Model: NY Subway (MTA) Arrival Tracking

## Subway Station Target (persisted config)

Reuses the existing station payload of `/build_info.json`, with **no schema change**:

```json
{ "version": 1, "stationId": "R16" }
```

with `/build_state.json` → `"state": "NY_METRO_BY_STATION"`.

| Field | Type | Rules |
|---|---|---|
| `stationId` | string, 1–23 chars | Must match an `id` in `/portal/subway_stations.json` (checked by the portal on submit). Pattern `^[A-Z0-9]{3}$` in today's data. |

**Loading** (`ConfigLoader::parseBuildInfoStationMode`): for `NY_METRO_BY_STATION`, fill **2** `BusTarget` rows (not `MAX_RUNTIME_TARGETS`), all with the same `stationId`. Bus-by-station keeps 3.

## BusTarget (runtime row, shared with bus modes)

One new field. Everything else is reused as-is.

| Field | Subway meaning | Notes |
|---|---|---|
| `stationId` | Platform-group ID | Same for both rows |
| `line` | Route, e.g. `"N"`, `"6X"`, `"GS"` | Drives the color lookup |
| `direction` **(new, `char`)** | `'N'`, `'S'`, or `'\0'` | `'\0'` for bus modes; renderer ignores it there |
| `destination` | Empty | Not shown (spec Q1). Headsign is logged only |
| `minutes_remaining` | From R4 | ≥ 0 |
| `last_known_ETA` | "HH:MM" NY local | Logs only |
| `is_realtime` | Always `true` | R3 / FR-005a |
| `no_data` | Set by `App` when `update()` returns false | Row shows red "-" |
| `has_next_arrival` | Always `false` | Subway rows show a single arrival each |

## SubwayArrival (fetcher cache, internal)

Produced by `SubwayArrivalParser`, which has no Arduino dependency.

| Field | Type | Source (API) | Validation |
|---|---|---|---|
| `line` | `char[MAX_LINE_LEN]` | `arrivals[].line` | Required, non-empty, else the entry is skipped |
| `direction` | `char` | `arrivals[].direction` | Must be `"N"` or `"S"`, else skipped |
| `arrivalEpoch` | `int64` | `arrivals[].arrivalTime` (ISO-8601 UTC) | Must parse, else fall back to `minutesAway` |
| `minutesAway` | `int` | `arrivals[].minutesAway` | Fallback only |
| `isAssigned` | `bool` | `arrivals[].isAssigned` | Logged only |

Capacity: 4 entries (`limit=4`). The parser drops entries already >60 s past and keeps API order (already sorted by time).

## SubwayStationEntry (portal list)

See [contracts/subway-stations-file.md](./contracts/subway-stations-file.md).

## Fetcher state (per cycle)

```text
            update() row 0                   update() row 1
 [stale] ──────────────► load() ─ok──► slot0 ───────────────► slot1 (or false → no_data)
                            │
                            └─fail──► stamp _loadedAtMs, log reason, return false
                                       row 1 sees fresh-but-failed cache → false, no second request
```

- `_loadedAtMs`: time of the last load attempt, successful or not.
- `_lastLoadOk`: whether that attempt succeeded.
- `_nextSlot`: reset to 0 on each load.
- Reload when the station changes or `now − _loadedAtMs ≥ FETCH_INTERVAL_MS/2`.

## BoardLayout (renderer mode)

`enum class BoardLayout { Bus, Subway }`, set once in `App::buildPipeline()` from the concrete build state. The default is `Bus`, so existing modes behave exactly as before.
