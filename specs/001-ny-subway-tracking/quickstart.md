# Quickstart: Validate NY Subway Tracking

Run these after implementation. Each step names the spec item it proves.

## Prerequisites

- PlatformIO CLI, ESP32-S3 board with 2× HUB75 panels, Wi-Fi with internet.
- `include/Secrets.h` present (copy from `Secrets.h.example`).
- The station list is generated: `python scripts/gen_subway_stations.py` → `data/portal/subway_stations.json` (committed; re-run only to refresh).

## 1. Unit tests on the PC (parser, slots, minutes, colors)

```bash
pio test -e native
```

Expected: every test passes. Covers the fixture [contracts/subwayinfo-arrivals.sample.json](./contracts/subwayinfo-arrivals.sample.json), the 0/1/2+ arrival cases, malformed JSON, a 429 outcome and the color table (FR-004a, FR-005a, FR-006, FR-007a).

## 2. API smoke check (no device)

```bash
curl -s "https://subwayinfo.nyc/api/arrivals?station_id=R16&limit=4"
```

Expected: the shape matches [contracts/subwayinfo-arrivals.md](./contracts/subwayinfo-arrivals.md). If it doesn't, stop: the contract has drifted.

## 3. Log-only run on hardware

Set `/build_state.json` to `NY_METRO_BY_STATION` and `/build_info.json` to `{"version":1,"stationId":"R16"}`, then:

```bash
pio run -e hw-log -t uploadfs
pio run -e hw-log -t upload
python serial_monitor.py
```

Expected, every ~30 s (SC-002):

```text
[NySubwayFetcher] R16: 4 arrivals (W 2m, R 2m)
[SerialRenderer]   row 0: line='W' dir=N 2 min LIVE
[SerialRenderer]   row 1: line='R' dir=S 2 min LIVE
```

The two rows are the two soonest arrivals regardless of line or direction (Story 1, scenario 2). Only one HTTP request appears per cycle.

## 4. Panel check (default env)

```bash
pio run -t upload
```

Expected (Story 1, scenarios 1 and 3; SC-003): two rows, each with a colored bullet (yellow with black text for N/Q/R/W), an arrow in the same color, and green minutes. If any line color (especially A/C/E blue) is hard to read, adjust it in `MtaLineColors.cpp`.

## 5. Failure handling (Story 2 scenario 3; FR-007a; SC-004)

| Do | Expect within one cycle |
|---|---|
| Unplug the router's WAN, or block `subwayinfo.nyc` | Both rows show red `-`; log `[NySubwayFetcher] … HTTP -1`; `serial_monitor.py` flags it |
| Late night at a quiet station (or a test with a 1-entry fixture) | Row 0 shows a train, row 1 shows red `-` (FR-006) |
| Restore the network | Rows return on the next cycle |

## 6. Setup portal and mode switching (FR-002, Story 3)

1. Build with `SKIP_PORTAL=0`, flash, and join the device's AP.
2. Pick **NY Metro by Station**, type `times`: four Times Sq entries appear, each with its lines. Pick `(N Q R W)` and save. Expected: the device shows N/Q/R/W trains.
3. Re-run the portal, pick **Bus by station**, and enter a bus station. Expected: the bus board (3 rows) returns, and no `[NySubwayFetcher]` lines appear in the log.
4. Try submitting a forged station ID (DevTools): it is rejected with "Pick a station from the list".
