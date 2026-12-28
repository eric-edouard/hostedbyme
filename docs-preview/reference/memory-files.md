---
title: Memory files
description: What are the files and their formats?
---

Life separates your durable data from rebuildable host state. Your data lives in a local Git repository (`OWNER_DATA_DIR`, by default `~/Life` in a checkout or inside the app's data folder) with no remote; rebuildable indexes, caches and logs live in `LIFE_STATE_DIR`.

Every stored record is UTF-8 plain text (JSON Lines, YAML or Markdown) validated by a Zod schema in `apps/server/src/records/`. Times are ISO 8601 with an offset, and local dates follow your time-zone log (`memory/zones.jsonl`).

## Directory files (`truth/`)

Only you write `truth/`, either directly or through `change_directory_entry`.

| Path | Format | What it holds |
| --- | --- | --- |
| `truth/me.md` | Markdown | Your profile, numbered goals and what Life may keep. |
| `truth/people.yaml` | YAML | People you know, with handles, aliases, relations, birthdays and languages. |
| `truth/organizations.yaml` | YAML | Organizations, their domains, handles and members. |
| `truth/areas.yaml` | YAML | Your life areas and their ids. |
| `truth/projects/<id>.md` | Markdown with frontmatter | Each project's status, area, people, chats, repos and notes. |

## Append-only memory (`memory/`)

Life treats `memory/` as append-only. Deletions and corrections append a record to `memory/corrections.jsonl` and are applied at read time; existing lines are not rewritten.

| Path | Format | What it holds |
| --- | --- | --- |
| `memory/units/YYYY-MM-DD.jsonl` | JSONL | Deterministic daily units from chats, mail, notes, voice and other sources. |
| `memory/episodes/YYYY-MM-DD.jsonl` | JSONL | Daily episodes produced from units. |
| `memory/observations/YYYY-MM-DD.jsonl` | JSONL | Extracted facts, to-dos, promises and quotes linked to sources. |
| `memory/pages/people/<slug>.md`, `memory/pages/areas/<slug>.md` | Markdown | Cited summary pages for people and areas. |
| `memory/situations/<slug>.json` | JSON | Current situation summaries for people and organizations. |
| `memory/communication-styles/` | JSON | Per-person and per-chat writing style profiles. |
| `memory/matter-log.jsonl` | JSONL | Event log for matters and their working notes. |
| `memory/requests-for-owner.jsonl` | JSONL | Cards waiting on your decision and their answers. |
| `memory/ledger.jsonl` | JSONL | Actions taken on your word, with evidence refs. |
| `memory/corrections.jsonl` | JSONL | Your corrections, outdated marks and deletions applied at read time. |
| `memory/zones.jsonl` | JSONL | Recorded time-zone offsets for bounding local days. |
| `memory/extracted.jsonl`, `memory/supersessions.jsonl`, `memory/verdicts.jsonl` | JSONL | Extraction state, retired observations and unit verdicts. |
| `memory/people-inferred.jsonl`, `memory/people-contacts.jsonl`, `memory/closeness.jsonl` | JSONL | Model-inferred people, Contacts matches and closeness scores. |
| `memory/read-replies/YYYY-MM.jsonl` | JSONL | Stored exchange reads, conversation summaries and voice naming replies. |
| `memory/appointments.json`, `memory/appointment-events.jsonl` | JSON / JSONL | Upcoming appointments and calendar sync events. |

Raw imported assistant exports (Claude and ChatGPT) are kept untouched in `imports/<source>/` beside `memory/`.

## Rebuildable host state (`LIFE_STATE_DIR`)

Files under `LIFE_STATE_DIR` are local to the host and are not committed to your data repository.

| Path | Format | What it holds |
| --- | --- | --- |
| `memory/index.sqlite` | SQLite | Rebuildable mirror of JSONL logs and projected search tables. |
| `memory/passages.sqlite` | SQLite | Rebuildable source-backed search passages. |
| `memory/vectors.sqlite` | SQLite | Normalized float16 embeddings keyed by text hash. |
| `memory/exchange-counts.json`, `memory/mentions/<YYYY-MM>.json`, `memory/recorded-days.json` | JSON | Nightly derived counts, mentions and recorded days. |
| `agent-service/agent-service.sqlite` | SQLite | Registered agents, waits, turns and queued events. |
| `plugins/<id>/`, `plugin-data/<id>/` | Files / JSON | Installed plugins and their settings, state and annotations. |

Next: [Architecture](/docs-preview/reference/architecture).
