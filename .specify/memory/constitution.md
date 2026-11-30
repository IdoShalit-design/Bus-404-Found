# Bus-404-Found Constitution

## Core Principles

### I. Hardware Behind Interfaces
Display and data source code MUST stay behind `IRenderer` and `IBusFetcher`.
A new city or transit API MUST be a new fetcher that fills `BusTarget`.
It MUST NOT change the core app or the display code.

### II. BusTarget Is the Only Data Contract
`BusTarget` is a class with private fields. Fetchers MUST fill it through its
setters (`setArrival`, `setNextArrival`, `setLine`, and others). Code MUST NOT
read or write its fields in another way.

### III. Pinned Toolchain (NON-NEGOTIABLE)
The platform and the HUB75 library are pinned to exact versions in
`platformio.ini`. A change to a pin is a deliberate act. It MUST have its own PR
that states the reason. Library ranges (`^`) are allowed only for libraries that
do not touch the chip at a low level.

### IV. Secrets Stay Out of Git
Wi-Fi credentials and API keys MUST NOT be committed. `include/Secrets.h` and
`data/wifi_credentials.json` stay in `.gitignore`. Only the `.example` files are
tracked.

### V. Embedded Limits
Code MUST respect the limits of the ESP32-S3: heap, stack, and the watchdog
timeout. A feature that allocates memory in a loop MUST be checked with the
heap diagnostics before merge. A rate-limited public API MUST be called within
its documented limit.

### VI. Time Zones Per City
Each city mode MUST use its own POSIX time zone string with daylight saving
rules (for example, New York uses `EST5EDT,M3.2.0,M11.1.0`). Code MUST NOT
assume the Israel time zone.

## Build and Test Constraints

- The default PlatformIO environment is `esp32-s3-devkitc-1`. A bare `pio run`
  MUST NOT build or flash the log-only environments (`sim`, `hw-log`).
- A change MUST build with `pio run` before it is merged.
- A change to the display, Wi-Fi, or fetch code SHOULD run on real hardware or
  in the hardware-in-the-loop CI. Serial logs are the evidence.
- Do not edit a checked-in file to switch a target. Use a named environment.

## Development Workflow

- Work in a branch. Open a PR. Keep each PR to one subject.
- A release uses a tag (`vMAJOR.MINOR.PATCH`) and a GitHub release.
- Comments MUST explain why a choice was made when the reason is not obvious
  from the code (the `platformio.ini` comments are the model).
- Specs, plans, and tasks for a feature live in `specs/` and are reviewed with
  the PR that implements them.

## Governance

This constitution supersedes other habits for this repository. A PR that breaks
a MUST rule needs a written reason in the PR description. To change a rule,
edit this file in a PR and raise the version.

**Version**: 1.0.0 | **Ratified**: 2026-11-30 | **Last Amended**: 2026-11-30
