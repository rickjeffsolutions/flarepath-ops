# CHANGELOG

All notable changes to FlarePath are documented here.

---

## [2.4.1] - 2026-03-18

- Fixed a regression in the EPA 40 CFR Part 63 threshold comparator that was occasionally double-counting combustion events during overlapping flare intervals — this was causing phantom deviation incidents to get queued for filing (#1337)
- Patched the XML serializer for Louisiana DEQ's portal after they quietly updated their schema in February and didn't tell anyone
- Minor fixes

---

## [2.4.0] - 2026-02-03

- Overhauled the wind-adjusted dispersion model to pull from NOAA's updated atmospheric stability classifications — Pasquill-Gifford category mapping was a bit stale and it showed in the plume spread estimates (#892)
- Added GIS bounding box validation on flare event records before audit trail writes; we were occasionally storing coordinates that were technically in the Gulf of Mexico
- Deviation incident reports now include a confidence score on the flow rate interpolation when sensor telemetry has gaps longer than 90 seconds, which the compliance guys apparently really wanted
- Performance improvements

---

## [2.3.2] - 2025-10-11

- Emergency patch for the Texas TCEQ e-portal integration — their XML endpoint started rejecting filings with a malformed namespace prefix and nobody noticed for about two weeks (#441)
- Hardened the real-time telemetry ingestion pipeline against dropped UDP packets from legacy Honeywell sensors; the buffer flush logic was not doing what I thought it was doing

---

## [2.3.0] - 2025-07-29

- Audit trail viewer now surfaces wind speed and direction metadata inline with each flare event record instead of requiring a separate lookup — small thing but cuts a lot of back-and-forth during an inspection
- Rewrote the regulatory filing scheduler to handle state agency portal outages more gracefully; previously a timeout would silently drop the job from the queue, which is obviously not acceptable (#617)
- Bumped minimum Python version to 3.11 and cleaned up some of the older async plumbing that was held together with prayers
- Performance improvements