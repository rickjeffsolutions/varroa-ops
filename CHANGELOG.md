# CHANGELOG

All notable changes to VarroaOps are documented here.

---

## [2.4.1] - 2026-04-29

- Fixed a race condition in the treatment cycle scheduler that was causing duplicate oxalic acid log entries when two hives in the same apiary block were updated within the same sync window (#1337)
- Patched the USDA APHIS report generator to stop omitting colony count totals when any hive in the set had a null mite wash reading — was silently dropping rows, which is bad when an inspector is standing in your barn
- Minor fixes

---

## [2.4.0] - 2026-03-11

- Reworked the mite load trend forecasting model to weight recent alcohol wash results more heavily; collapse risk scores should feel a lot more responsive now instead of lagging a week behind what the sensor data is already telling you
- Added tamper-evident ledger export to PDF — mostly for commercial ops that need to hand something physical to a state apiarist (#892)
- EU BeeKeeping Regulation report template updated to reflect the April 2025 amendment on treatment substance disclosure fields; old template is still selectable if you're filing retroactively
- Performance improvements

---

## [2.3.2] - 2025-12-02

- Hive sensor ingestion pipeline now handles dropped packets from the more common Bluetooth-based mite monitoring hardware without stalling the entire sync job (#441)
- Fixed the apiary map view clipping hive status badges on Safari — somehow this survived testing for four months

---

## [2.3.0] - 2025-10-14

- Initial release of the audit ledger sync feature; treatment records are now written to an append-only log with per-entry checksums so nothing can quietly get edited after the fact
- Oxalic acid treatment cycle UI got a significant overhaul — you can now define a vaporization schedule across multiple hive groups and the app will remind you at each interval instead of making you do the calendar math yourself
- Added bulk import for legacy spreadsheet data (CSV only for now, Excel support is on the list), which I know is the thing everyone has been asking about since launch