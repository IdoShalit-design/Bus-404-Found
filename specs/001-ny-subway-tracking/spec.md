# Feature Specification: NY Subway (MTA) Arrival Tracking

**Feature Branch**: `001-ny-subway-tracking`

**Created**: 2026-11-30

**Status**: Draft

**Input**: User description: "Add support for tracking NY subway (MTA) arrivals as a new data source, alongside the existing CurlBus bus-arrival fetching. Users should be able to configure one or more NY subway stations/lines to track, and see upcoming train arrivals displayed on the existing HUB75 LED matrix panel using the same color-coded status conventions (e.g. live/real-time vs scheduled vs no-data) already used for buses. This should fit into the existing extensible architecture (IBusFetcher-style interface) so it can coexist with or replace the bus data source depending on configuration."

## Clarifications

### Session 2026-11-30

- Q: What label should each row show next to the line symbol: a direction word, the final stop, or just N/S? → A: Just a compact direction marker — "N"/"S" (or ↑/↓), no text; exact glyph settled at planning.
- Q: How should the user pick their subway station on the setup page? → A: From a searchable list of all MTA subway stations (station names shown; the station's identifier is stored behind the scenes).
- Q: When should a subway arrival count as "scheduled" rather than "live"? → A: Live = a train the MTA feed reports as actually tracked/assigned; Scheduled = a trip present in the feed but not yet assigned to a physical train (e.g., not yet departed its terminal). No on-device timetable. *(Superseded at planning: the data source reports every train as unassigned; see the live-status clarification below.)*
- Q: When only one train is coming, what should the empty second row show? → A: Row 2 shows the existing "no data" marker.
- Q: If the station needs several MTA feeds and only some respond, what should the board show? → A: Show the soonest two from the feeds that responded; skip and log any failed or malformed feed; show "no data" only if every feed fails. *(Superseded: the chosen data source merges MTA's feeds into one per-station response, so the device sees a single success-or-failure; see FR-007a.)*
- Q: Where does the device get real-time subway data? → A: The subwayinfo.nyc JSON API (decided in earlier planning discussions): one request per station returns all lines and both directions, with N/S direction, minutes away, and an assigned-train flag.
- Q: The data source splits large stations by platform group (e.g., Times Sq-42 St is four IDs: 1/2/3, N/Q/R/W, 7, S). What does one configured station mean? → A: One platform group. The setup list shows each group separately, labeled with its name and lines (e.g., "Times Sq-42 St (N Q R W)").
- Q: Live samples show every train as not yet assigned, even 2 minutes away. How should live vs scheduled work? → A: Every arrival the data source returns is a real-time prediction and is shown as "live". The "scheduled" status is not used for the subway; failures still show "no data".

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Track arrivals at a NY subway station (Priority: P1)

As someone who commutes via the NYC subway, I want to configure my local subway station on the device so I can see upcoming train arrivals at a glance, the same way the display already shows upcoming bus arrivals.

**Why this priority**: This is the entire value of the feature — without live subway arrivals shown on the device, there is nothing to ship. It must work before any other subway capability matters.

**Independent Test**: Configure the device to track a single NY subway station, power it on, and confirm it shows upcoming train arrivals (line, direction marker, and minutes remaining) for that station, without needing bus tracking configured at all.

**Acceptance Scenarios**:

1. **Given** a device configured to track a specific NY subway station, **When** the device fetches live data, **Then** it displays the next trains serving that station on a two-row board, each row showing the line symbol, a compact direction marker (northbound/southbound, e.g. "N"/"S" or ↑/↓, no text label), and minutes-until-arrival.
2. **Given** the station is served by multiple lines and in both directions, **When** arrivals are fetched, **Then** the device collects all upcoming arrivals at the chosen station and shows the next two in time order, regardless of line or direction.
3. **Given** a row is displaying a train, **When** it is rendered, **Then** the line symbol (e.g., "A", "6", "N") and the direction marker are drawn in that line's official MTA color (e.g., blue for A/C/E, green for 4/5/6, yellow for N/Q/R/W).

---

### User Story 2 - See live-vs-unavailable status for trains (Priority: P2)

As a user relying on the display to decide when to leave, I want each row to be color-coded as live or unavailable, using the same colors as bus arrivals today, so I can tell a real countdown from a failed refresh.

**Why this priority**: Builds trust in the numbers shown by Story 1; without it, users can't tell a working countdown from a broken one. The core "see arrivals" value already exists without this.

**Independent Test**: With a station configured, trigger conditions where (a) the data source returns arrivals and (b) no data is available at all, and confirm each renders with the matching status color already used for buses.

**Acceptance Scenarios**:

1. **Given** the subway data source returns an upcoming train, **When** it is displayed, **Then** its minutes are marked with the same "live" indicator used for real-time buses.
2. **Given** any subway arrival, **When** it is displayed, **Then** it is never marked with the "scheduled" indicator (the subway data source provides real-time predictions only).
3. **Given** the subway data feed cannot be reached or returns nothing for the configured station, **When** the device attempts to refresh, **Then** the row shows the same "no data" indicator used when a bus fetch fails.

---

### User Story 3 - Switch a device between tracking buses and tracking the subway (Priority: P3)

As an owner who might repurpose the device, I want to choose at setup whether this device tracks buses or NY subway trains, the same way I already choose between the two existing bus-tracking modes.

**Why this priority**: Extends the feature's reach (reuse the same hardware for a different commute) but isn't required for the core subway-tracking value delivered by Stories 1-2.

**Independent Test**: Set up a device choosing the NY subway tracking mode, confirm it behaves per Stories 1-2; reconfigure the same device back to a bus-tracking mode and confirm it reverts to showing bus arrivals as before.

**Acceptance Scenarios**:

1. **Given** a device being set up, **When** the user selects NY subway tracking as its mode, **Then** the device subsequently shows only subway arrivals.
2. **Given** a device already set up for NY subway tracking, **When** the user re-runs setup and selects a bus-tracking mode instead, **Then** the device switches to showing bus arrivals and no longer attempts subway fetches.

---

### Edge Cases

- What happens when the configured subway station has no trains scheduled for a sustained period (e.g., a line is suspended overnight)? The row follows the existing "no data" treatment.
- A mistyped station cannot occur, since stations are picked from a list (FR-002). If a previously chosen station later stops being served (e.g., closed for reconstruction), the rows follow the existing "no data" treatment (FR-007).
- What happens when a station has more upcoming arrivals than the display has rows for? Only the two soonest arrivals are shown; the rest are omitted until they become the soonest.
- What happens when the station has only one upcoming arrival? Row 1 shows that train; row 2 shows the existing "no data" marker.
- What happens when one line has several trains arriving sooner than any other line's? The same line may then fill both rows.
- What happens during a temporary service change (e.g., a line skipping the configured station for planned work)? That line simply has no arrivals; the rows fill with the other lines' trains, or show "no data" if none remain.
- What happens if the subway data source is reachable but returns malformed or unexpected data? The refresh is treated as failed: both rows show "no data" and the failure is logged (FR-007a).
- What happens if the subway data source rate-limits the device or is temporarily down? Same as any failed refresh: "no data" until a later refresh succeeds (FR-007, FR-007a).

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: System MUST allow a device to be configured, at setup time, to track NY subway (MTA) arrivals instead of bus arrivals.
- **FR-002**: System MUST let the user choose which NY subway station to track, during setup, from a searchable list of all MTA subway stations, where each platform group is a separate entry labeled with its name and lines (e.g., "Times Sq-42 St (N Q R W)"); free-text or raw stop-ID entry is not offered, so only real stations can be selected.
- **FR-003**: System MUST automatically refresh subway arrival data on the same cadence used for bus arrivals today.
- **FR-004**: System MUST display subway arrivals on a board of exactly two rows (differing from the bus board layout), each row showing the line symbol, a compact northbound/southbound direction marker (e.g. "N"/"S" or ↑/↓; no destination or "Uptown"/"Downtown" text), and minutes remaining.
- **FR-004a**: System MUST render each row's line symbol and direction marker in the official MTA color of that line.
- **FR-005**: System MUST convey each row's status (live or no-data) by the color of its minutes text, using the existing bus status colors, so it does not conflict with the line-color rendering of the symbol and direction marker.
- **FR-005a**: System MUST show every arrival returned by the subway data source as "live". The "scheduled" status is not used for the subway (no on-device timetable); when data is unavailable, the "no data" treatment (FR-007) applies.
- **FR-006**: System MUST collect all upcoming arrivals at the configured station platform group (all its lines, both directions) and show the next two soonest, ordered by arrival time. Any row with no arrival to fill it (fewer than two upcoming trains) MUST show the existing "no data" marker.
- **FR-007**: System MUST fall back to the existing "no data" treatment when subway arrival data cannot be retrieved for the configured station (e.g., feed unreachable, invalid station, no service).
- **FR-007a**: System MUST treat a subway refresh that fails, is rate-limited, or returns malformed data as a failed refresh: apply the "no data" treatment (FR-007) and log the failure to the serial output, the same way failed bus fetches are logged today.
- **FR-008**: Users MUST be able to reconfigure a device from subway tracking back to bus tracking (or vice versa) without needing different hardware.
- **FR-009**: System MUST treat the configured subway target as a whole station platform group, not a single direction; each displayed arrival shows its own direction marker (northbound or southbound).

### Key Entities

- **NY Subway Station Target**: A user-configured point of interest representing one NY subway station platform group (as listed by the data source, e.g. "Times Sq-42 St (N Q R W)") that the device tracks, chosen by name from the station list and stored by its identifier; analogous to today's bus station target.
- **Train Arrival**: An upcoming train's line, direction (northbound/southbound), and estimated minutes remaining (always live); analogous to today's bus arrival.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: A user can set up a device to track their NY subway station and see live arrivals within the same setup time it currently takes to configure bus tracking — no added setup steps beyond choosing the mode and station.
- **SC-002**: Displayed subway arrival times are refreshed at least as often as bus arrivals are today (currently every 30 seconds).
- **SC-003**: Users can visually tell live and unavailable subway rows apart at a glance, without consulting a legend, and can identify the line by its color and symbol.
- **SC-004**: When a subway feed outage or invalid station occurs, the device clearly shows "no data" rather than a stale or blank row, within one refresh cycle.

## Assumptions

- The device tracks either buses or NY subway trains at a time, chosen during setup — mirroring how it already offers two distinct bus-tracking modes today. Simultaneous mixed bus-and-subway rows on one screen is out of scope for this feature.
- A configured subway station can be served by several lines in both directions; the subway board has two rows (unlike the bus board's three), filled with the next two arrivals at the station in time order, with no per-line or per-direction filtering.
- Subway status reuses the existing bus status colors (no new category), shown on the minutes text because the symbol and direction marker use line colors. Only "live" and "no data" occur for the subway.
- Line colors follow the official MTA subway palette.
- The refresh cadence for subway data matches the existing bus refresh cadence (currently every 30 seconds) unless later tuning proves otherwise necessary.
- Only MTA subway service is in scope; MTA buses, PATH, LIRR, Metro-North, and other NY-area transit are out of scope for this feature.
- Each configured subway target represents one station platform group (both directions); one target slot covers it. Large complexes (e.g., Times Sq) are several groups, and tracking more than one at once is out of scope.
- Real-time subway data comes from the third-party subwayinfo.nyc JSON API, not directly from the MTA. It is outside the project's control (no uptime guarantee or published terms of use found), so an outage on its side shows as "no data" on the device. Its anonymous rate limit (reportedly 10 requests/minute) comfortably covers a 30-second refresh; an optional API key raises it if needed.
- The station list used during setup (FR-002) must be available while the device is in setup mode without internet access, so it cannot be looked up live from the data source at that time.
