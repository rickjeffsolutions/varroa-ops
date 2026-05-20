# Changelog

All notable changes to VarroaOps will be documented here.
Format loosely based on Keep a Changelog. Loosely. Don't @ me.

---

## [1.4.2] - 2026-05-20

### Fixed
- Sensor sync was dropping packets on colonies >48h offline — finally tracked down
  the off-by-one in `poll_interval` rounding. Blamed it on the firmware for three weeks.
  It was us. It was always us. (#441)
- Ledger entries with null `treatment_date` were silently corrupting the weekly roll-up.
  Added a guard but honestly we should've had this from day one — TODO: ask Ragnhild
  about adding schema validation at the API layer before this bites us again
- Fixed double-write bug when hive sensor reconnects after sleep cycle. Was causing
  phantom mite count spikes. Tobias noticed this in March and I kept forgetting to fix it.
  Fixed. Sorry Tobias.
- `syncHiveState()` now correctly handles partial payloads from BLE devices — previously
  it would just bail on the whole batch. Bad behavior. CR-2291.

### Changed
- Ledger view now groups by apiary before colony — seems obvious in retrospect,
  no idea why we had it the other way. Probably my fault from the original MVP sprint
- Mite count thresholds updated per COLOSS 2025-Q4 guidelines (was using 2023 values,
  whoops — noticed by a user in the forum, not by us, embarrassing)
- Improved error messages on sensor pairing failure. The old message was literally
  "error: see logs". Inexcusable. Changed to something a human can read.

### Added
- New `force_sync` endpoint for manual triggering without waiting for poll cycle.
  Been meaning to add this since November — JIRA-8827
- Basic retry logic on ledger write failures. Three attempts, exponential backoff.
  Should've had this in v1.0 but hier sind wir.

---

## [1.4.1] - 2026-04-03

### Fixed
- Hotfix: registration flow was broken for new apiaries created after March 28 deploy.
  Timezone issue. Always a timezone issue. // пока не трогай это
- PDF export for mite logs wasn't including the apiary header row on page 2+

### Changed
- Bumped `sensor-bridge` dependency to 3.1.7 (had a memory leak we were hitting on
  long-running daemon installs)

---

## [1.4.0] - 2026-03-11

### Added
- Multi-apiary dashboard — finally. Only took 8 months of user requests.
- Treatment ledger with full audit trail (who applied what, when, which colony)
- BLE sensor support for TempMesh v2 hardware (v1 still works, don't panic)
- CSV export for ledger data — Fatima asked for this back in January, here it is

### Changed
- Sensor polling now configurable per-colony instead of global. Big one.
- Auth tokens now expire after 90 days instead of never (security review said "please")

### Fixed
- Colony archive wasn't actually archiving, just hiding from default view. Real fix now.
- Mite count graph Y-axis was sometimes starting at -1 for reasons nobody could explain

---

## [1.3.x] - 2025 (various)

Several patch releases through the year. Mostly stability stuff, one nasty race condition
in the sync queue that took us embarrassingly long to find. See git log if you care.
The `1.3.4` release broke PDF generation for about 6 hours on a Tuesday. Sorry everyone.

---

## [1.2.0] - 2025-06-18

### Added
- Initial sensor sync architecture (rough but functional)
- Hive ledger v1 (very basic, many limitations, we knew)
- Email alerts for threshold breaches

---

## [1.0.0] - 2025-01-07

Initial release. It works. Mostly.