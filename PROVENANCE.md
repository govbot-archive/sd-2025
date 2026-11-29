# Provenance: South Dakota 2025 Regular Session

This repo is the archive of one finished legislative session: **South Dakota 2025 Regular Session**
(OpenStates session id `2025`, 2025-01-14 to 2025-03-31). It holds only that session's folder:

    country:us/state:sd/sessions/2025/

| | |
|---|---|
| Bills | 571 |
| Files | 1,639 |
| Bills with roll-call votes | 497 |
| OpenStates' count when copied | 571 (API 2026-11-28) |
| Source | windy-civi V1: [`windy-civi-pipelines-V1-archived/sd-data-pipeline`](https://github.com/windy-civi-pipelines-V1-archived/sd-data-pipeline) |
| Source commit | [`fa71661871a336a08bb9f28be978363f3f3dff6d`](https://github.com/windy-civi-pipelines-V1-archived/sd-data-pipeline/tree/fa71661871a336a08bb9f28be978363f3f3dff6d) (2025-07-28T19:08:22+00:00) |
| Built on | 2026-11-29 |

**How it was built**

- The source commit above is the last scrape that held this session. Its `_data/sd/` was formatted
  by Govbot's formatter (`actions/format/main.py`, govbot main at [`27ee8a42253c2d55c18ce97b36779dc29caac2fa`](https://github.com/chihacknight/govbot/tree/27ee8a42253c2d55c18ce97b36779dc29caac2fa)) into an empty repo.
- `backfill_logs.py` then replayed every scrape in the source repo (2 scrapes), so
  **`first_seen` = the date of the first scrape that had the item**.
- The V1 scrapes end in late July 2025, so nothing after that date is here.

Data license: CC BY 4.0 (credit Govbot, Chi Hack Night). Made by
[chihacknight/govbot](https://github.com/chihacknight/govbot).
