# Implementation Plan: NY Subway (MTA) Arrival Tracking

**Branch**: `001-ny-subway-tracking` | **Date**: 2026-11-30 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `specs/001-ny-subway-tracking/spec.md`

## Summary

Replace the placeholder `MetroFetcherStub` behind the existing `NY_METRO_BY_STATION` build state with a real fetcher, `NySubwayFetcher`. Once per 30-second cycle it calls the subwayinfo.nyc JSON API for one station platform group and gives the two soonest arrivals (any line, any direction) to the two board rows. The HUB75 panel gets a second layout for subway mode: two rows, each with an MTA-colored line bullet, an N/S arrow in the line color, and the minutes drawn in the existing status color (green = live, red = no data; "scheduled" is never used for the subway). The setup portal swaps the free-text station field for a searchable picker. The picker is fed from a station list bundled into LittleFS, because the portal runs without internet. JSON parsing, slot assignment, minutes math and the line-color lookup stay free of Arduino code, so they can be unit tested on a PC with `pio test -e native`.

Most of the plumbing already exists: the build state, its persisted name, the portal mode card, the `build_info.json` station payload and the config loader all handle `NY_METRO_BY_STATION` today. The new work is in the fetcher, the renderer layout, the portal picker, and tests.

## Technical Context

**Language/Version**: C++17 (Arduino core 3.3.x on ESP-IDF 5.5, via the pinned pioarduino platform `55.03.311`); Python 3 for the station-list generator script; vanilla JS in the portal page.

**Primary Dependencies**: ArduinoJson 6.21 (already used), `HTTPClient` + `WiFiClientSecure` (already used), ESP32-HUB75-MatrixPanel-DMA 3.0.14 + Adafruit GFX (already used). No new libraries.

**Storage**: LittleFS. `/build_info.json` (existing station payload, unchanged schema), plus a new read-only `/portal/subway_stations.json` (~500 entries, ~25 KB).

**Testing**: PlatformIO Unity tests on a new `[env:native]` (host PC) for the pure logic. The `sim` (Wokwi) and `hw-log` environments with `serial_monitor.py` cover end-to-end checks. Manual panel check per [quickstart.md](./quickstart.md).

**Target Platform**: ESP32-S3-DevKitC-1 with PSRAM, 2× 64×32 HUB75 panels (128×32).

**Project Type**: Embedded firmware (single PlatformIO project) with an on-device web portal.

**Performance Goals**: One HTTPS request per 30 s refresh (SC-002); the board updates within one cycle of a failure (SC-004).

**Constraints**: Anonymous API limit ≈10 requests/min (we use 2). The JSON buffer must stay small (≤4 KB, using `limit=4` plus a filter). The renderer must not be re-created after Wi-Fi starts (see the `Builder.cpp` comment about DMA re-allocation). The portal has no internet access.

**Scale/Scope**: 1 configured platform group, 2 rows, ~500 selectable stations.

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

`.specify/memory/constitution.md` is still the unfilled template, so there are no ratified principles to gate on. **Result: PASS (vacuous).** The design follows the conventions the codebase already shows instead:

| Existing convention (from code) | How this plan follows it |
|---|---|
| Fetchers implement `IBusFetcher::update(BusTarget&)` and copy into owned buffers, never alias | `NySubwayFetcher` copies from its arrival cache, like `CurlBusFetcherByStation` |
| One fetch per cycle, shared across rows through a short TTL cache | Same pattern: TTL = `FETCH_INTERVAL_MS / 2` |
| Every fetch failure is logged to serial (watched by `serial_monitor.py`) | Each failure path logs a `[NySubwayFetcher]` line with its reason |
| The renderer is created once in `initDisplay()`, never rebuilt | The subway layout is a mode switch on the existing renderer, not a new renderer |
| Build-state names have a single owner (`BuildStateNames.cpp`) | Unchanged; no new state is added |

Re-check after Phase 1: **PASS.** No new projects, libraries or build states.

## Project Structure

### Documentation (this feature)

```text
specs/001-ny-subway-tracking/
├── plan.md              # This file
├── research.md          # Phase 0: decisions + rationale
├── data-model.md        # Phase 1: entities, fields, state
├── quickstart.md        # Phase 1: how to validate end-to-end
├── contracts/
│   ├── subwayinfo-arrivals.md        # External API contract the fetcher relies on
│   ├── subwayinfo-arrivals.sample.json  # Captured response, used as test fixture
│   ├── subway-stations-file.md       # /portal/subway_stations.json format
│   └── subway-board-layout.md        # Pixel layout of the 2-row subway board
├── checklists/requirements.md
└── tasks.md             # Phase 2 (/speckit-tasks, not created here)
```

### Source Code (repository root)

```text
include/
├── Structs.h                        # MODIFY: add `char direction` to BusTarget
├── Config.h                         # MODIFY: NY time zone constant, SUBWAY_ROWS = 2
├── Display/
│   ├── IRenderer.h                  # MODIFY: add setLayout(BoardLayout) (default no-op)
│   ├── HUB75Display.h               # MODIFY: subway row drawing, arrow icons
│   ├── SerialRenderer.h             # MODIFY: honor layout in log output
│   └── MtaLineColors.h              # NEW: line -> RGB565 + text color (pure)
└── Fetchers/
    ├── NySubwayFetcher.h            # NEW: IBusFetcher for subwayinfo.nyc
    └── SubwayArrivalParser.h        # NEW: pure JSON -> SubwayArrival[] (no Arduino)

src/
├── App.cpp                          # MODIFY: per-mode TZ + setLayout + row count
├── Display/
│   ├── HUB75Display.cpp             # MODIFY: drawSubwayRow()
│   ├── SerialRenderer.cpp           # MODIFY
│   └── MtaLineColors.cpp            # NEW
├── Fetchers/
│   ├── NySubwayFetcher.cpp          # NEW (HTTP + cache + slot hand-out)
│   ├── SubwayArrivalParser.cpp      # NEW (pure)
│   └── MetroFetcherStub.*           # DELETE once NySubwayFetcher is wired in
└── RuntimeBuild/
    ├── Builder.cpp                  # MODIFY: NY_METRO -> NySubwayFetcher
    ├── ConfigLoader.cpp             # MODIFY: NY_METRO targetCount = 2
    └── RuntimeBuildPortal.cpp       # MODIFY: serve station list; validate ID

data/portal/
├── index.html                       # MODIFY: searchable station picker for NY mode
└── subway_stations.json             # NEW (generated, committed)

scripts/
└── gen_subway_stations.py           # NEW: builds subway_stations.json from MTA open data

test/
├── fixtures/subwayinfo_arrivals_R16.json  # NEW (copy of contracts sample)
├── test_subway_parser/test_main.cpp       # NEW
├── test_subway_slots/test_main.cpp        # NEW
└── test_mta_colors/test_main.cpp          # NEW

platformio.ini                       # MODIFY: add [env:native] for unit tests
.github/workflows/ci.yml             # NEW (optional, P3): build all envs + native tests
```

**Structure Decision**: Single PlatformIO project, following the existing `include/` + `src/` split by area (`Fetchers/`, `Display/`, `RuntimeBuild/`). Pure logic (parser, slot assignment, colors) sits in files that don't include `Arduino.h`, so the `native` environment can compile them through `test_build_src` / `build_src_filter`.

## Phase 0 / Phase 1 outputs

- [research.md](./research.md): 10 decisions (data source shape, station identity, live status, minutes math, time zone, slot hand-out, layout, station list source, testing, TLS).
- [data-model.md](./data-model.md)
- [contracts/](./contracts/)
- [quickstart.md](./quickstart.md)

## Spec changes made during planning

Two live-API findings changed the spec; the user approved both and they are recorded in spec.md → Clarifications:

1. **Station = platform group.** subwayinfo.nyc IDs are per platform group (Times Sq is `127`, `R16`, `725`, `902`). FR-002, FR-006 and FR-009 were updated.
2. **No "scheduled" for the subway.** `isAssigned` was `false` for every train in both samples, even 2 minutes out. Every returned arrival is now "live" (FR-005a, Story 2).

## Complexity Tracking

No constitution violations to justify.
