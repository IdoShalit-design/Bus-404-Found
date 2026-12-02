# Research: NY Subway (MTA) Arrival Tracking

All Technical Context unknowns are resolved below. Live API observations are from 2026-11-30.

## R1. Data source and request shape

- **Decision**: `GET https://subwayinfo.nyc/api/arrivals?station_id=<ID>&limit=4`, anonymous, one request per refresh.
- **Rationale**: It returns JSON already sorted by `arrivalTime`, merged across MTA's per-line feeds, with `line`, `direction` (N/S), `minutesAway` and `arrivalTime`. `limit=4` covers two rows, plus slack for entries the parser drops as already departed, and keeps the body around 1.5 KB. At 2 requests/min we stay well under the ~10/min anonymous limit.
- **Alternatives considered**: MTA GTFS-RT directly (protobuf, large feeds, one feed per line group: rejected for RAM and complexity); an `X-API-Key` header (not needed at this rate; can be added later without changing the design).

## R2. What a "station" is

- **Decision**: One subwayinfo.nyc station ID = one **platform group** (the GTFS parent stop, e.g. `R16` = Times Sq N/Q/R/W).
- **Rationale**: That's how the API is keyed. Merging a whole complex would need up to 4 requests per cycle and would push against the rate limit. The user approved this, and the spec was updated (FR-002/006/009).
- **Alternatives considered**: Merging all of a complex's IDs on the device (rejected: 4× requests, more RAM, more failure modes).

## R3. Live vs scheduled

- **Decision**: Every parsed arrival gets `is_realtime = true`. `isAssigned` is parsed but ignored, apart from a debug log.
- **Rationale**: `isAssigned` was `false` in every sample (10/10 at R16, 3/3 at 127), including trains 2 minutes out, so it doesn't separate live from scheduled in this source. The user approved this (FR-005a revised).
- **Alternatives considered**: Using `isAssigned` as the rule (would paint every row yellow); a timetable on the device (rejected in clarification).

## R4. Minutes remaining

- **Decision**: `minutes = floor((arrivalTime_epoch − now_epoch) / 60)`, clamped at ≥ 0, where `arrivalTime` is ISO-8601 UTC (`…Z`) and `now` is `time(nullptr)` after the existing NTP sync. If the clock isn't synced (epoch < 2020), use the API's `minutesAway`. Entries more than 60 s in the past are dropped.
- **Rationale**: In samples, `minutesAway` lagged `lastUpdated` by about a minute; using the absolute time keeps the countdown fresh. Epoch math doesn't depend on the time zone.
- **Alternatives considered**: Trusting `minutesAway` only (staler); Arduino `getLocalTime` with HH:MM strings, as the bus fetcher does (fragile across midnight and time zones).

## R5. Time zone

- **Decision**: `syncClock()` picks the time zone by build state: `NY_METRO_BY_STATION` → `EST5EDT,M3.2.0,M11.1.0`, otherwise the existing Israel `TIME_ZONE`. `last_known_ETA` ("HH:MM", used only in logs for the subway) is formatted in NY local time.
- **Rationale**: The ETA logs should read in station-local time. The countdown itself doesn't depend on the time zone (R4).
- **Alternatives considered**: Leaving it on Israel time (logs show times 7 hours off: confusing when comparing with MTA apps).

## R6. Giving arrivals to rows (slot hand-out)

- **Decision**: `NySubwayFetcher` caches one snapshot per cycle (TTL = `FETCH_INTERVAL_MS / 2`, the same as `CurlBusFetcherByStation`) and keeps a `_nextSlot` counter that resets on every reload. Each `update()` call takes `arrivals[_nextSlot++]`. If no arrival is left, it returns `false`, and `App` marks the row `no_data` (FR-006: an empty row shows "no data"). A **failed** load also stamps `_loadedAtMs`, so the second row doesn't trigger a second request in the same cycle.
- **Rationale**: Fits the existing `IBusFetcher` contract unchanged. Unlike the bus fetcher, the same line may fill both rows (spec edge case), so there's no "served lines" filter.
- **Alternatives considered**: Changing `IBusFetcher` to fill the whole board at once (cleaner, but touches all fetchers: out of scope).

## R7. Board layout and status indicator

- **Decision**: Add `enum class BoardLayout { Bus, Subway }` and `IRenderer::setLayout()` (default no-op). `App::buildPipeline()` calls it after `build()`. The subway layout has 2 rows of 16 px: a filled circle "bullet" in the line color with the route letter inside (black text on yellow N/Q/R/W, white on the others), an 8×8 up/down arrow in the line color, and the minutes in text size 2 colored green (live) or red "-" (no data). Exact pixels: [contracts/subway-board-layout.md](./contracts/subway-board-layout.md).
- **Rationale**: The status color goes on the minutes, so it doesn't clash with line colors (FR-005). A mode switch avoids rebuilding the renderer, which the code warns breaks DMA after Wi-Fi starts.
- **Alternatives considered**: A separate `SubwayHUB75Display` class (would need a rebuild after Wi-Fi: rejected); a status dot (less readable at 128×32).

## R8. Line colors

- **Decision**: Static table in `MtaLineColors.cpp` keyed by route string. Express and shuttle variants share their base color (`6X`→6, `7X`→7, `FX`→F, `GS`/`FS`/`H`→shuttle grey). Unknown routes → white.

  | Routes | MTA color | RGB | Text |
  |---|---|---|---|
  | A C E | blue | #0039A6 | white |
  | B D F M | orange | #FF6319 | white |
  | G | lime | #6CBE45 | white |
  | J Z | brown | #996633 | white |
  | L | grey | #A7A9AC | white |
  | N Q R W | yellow | #FCCC0A | black |
  | 1 2 3 | red | #EE352E | white |
  | 4 5 6 | green | #00933C | white |
  | 7 | purple | #B933AD | white |
  | GS FS H | dark grey | #808183 | white |
  | SI (SIR) | blue | #1D2F6F | white |

- **Rationale**: These are the official MTA brand colors. RGB565 values are computed at compile time. On LED panels, dark blue (#0039A6) may look dim, so tune it on hardware during quickstart step 4.
- **Alternatives considered**: Colors from the API (it doesn't provide any).

## R9. Station list for the portal

- **Decision**: `scripts/gen_subway_stations.py` (run on a PC; output committed) builds `data/portal/subway_stations.json` from the NY State open-data "MTA Subway Stations" dataset (`GTFS Stop ID`, `Stop Name`, `Daytime Routes`, `Borough`). It writes one entry per GTFS Stop ID. The portal serves the file at `/subway-stations.json`, and the page filters it client-side as the user types. On submit, the server checks that the ID is in the file.
- **Rationale**: The portal has no internet (spec assumption). GTFS Stop IDs are the same IDs subwayinfo.nyc uses (`127`, `R16` were verified). ~25 KB fits easily in LittleFS.
- **Alternatives considered**: Paging `subwayinfo.nyc/api/stations` from the script (an unofficial, unversioned source of truth); a `<datalist>` with all entries inline in `index.html` (bloats the page every mode pays for).
- **Verify during implementation**: that the dataset's column names match, and spot-check 5 IDs against `/api/arrivals`.

## R10. Testing and TLS

- **Decision (testing)**: Add `[env:native]` (`platform = native`, ArduinoJson only) and Unity tests for the parser (using the captured fixture), slot hand-out, minutes math and the color table. Keep end-to-end checks on the `sim`/`hw-log` builds plus `serial_monitor.py`. CI workflow (build every env + run native tests) is optional, priority P3.
- **Decision (TLS)**: `WiFiClientSecure::setInsecure()`, the same as the curlbus fetcher.
- **Rationale**: The parser and slot logic are where the bugs will be, and they can run on a PC in milliseconds. `setInsecure` matches the existing threat model (read-only public data). Pinning a CA cert is a project-wide follow-up, not this feature.
- **Alternatives considered**: Hardware-in-the-loop CI (needs a self-hosted runner: deferred).
