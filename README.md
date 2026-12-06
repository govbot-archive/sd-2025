# South Dakota legislature: 2025 Regular Session (2025)

**A finished legislative session, archived.** 2025-01-14 to 2025-03-31.
Part of [Govbot](https://github.com/chihacknight/govbot), open, version-controlled
U.S. legislation data built from OpenStates scrapes (Chi Hack Night).

## What this repo is
One session's bills, rebuilt from the scrapes of windy-civi's V1 pipeline, Govbot's predecessor (a late-July 2025 snapshot), when Govbot moved to one repo per session
(Nov 2026). Nothing here is scraped again. Corrections are made as visible commits until the repo
is locked read-only.

| | |
|---|---|
| This session's data | this repo |
| The scrapes it was rebuilt from | [windy-civi-pipelines-V1-archived/sd-data-pipeline](https://github.com/windy-civi-pipelines-V1-archived/sd-data-pipeline) |
| Current sessions | [govbot-data](https://github.com/govbot-data) |
| Every jurisdiction and repo | [catalog.json](https://chihacknight.github.io/govbot/catalog.json) · [llms.txt](https://chihacknight.github.io/govbot/llms.txt) |
| Where this copy came from | [PROVENANCE.md](PROVENANCE.md) |

## Known gaps
- No bill text: the windy-civi V1 copy it was built from holds no bill text, and text was never extracted for it. Where a bill lists `versions` in its `metadata.json`, they link to the official text.
- Snapshot of late July 2025: anything that happened after 2025-07-28 is missing, and every action carries 2025-07-28 as `first_seen`, not the date it happened.

## Layout
`country:us/state:sd/sessions/2025/bills/{bill id}/`
- `metadata.json`: the bill (title, sponsors, actions, versions, sources)
- `action_logs.jsonl`: one line per action. `first_seen` is the date of the first scrape that had it.
- `vote_event_logs.jsonl`: one line per roll call. A vote can appear more than once; the last line per `id` is the current one.

## Licence
Data: CC BY 4.0. Credit "Govbot (Chi Hack Night)".
