---
title: Memory processing pipeline
description: Pipeline that converts messages, recordings, mail and notes into units, episodes, cited facts and pages.
code:
  - apps/server/src/host/night/nightly.ts
  - apps/server/src/host/night/processing-steps.ts
  - apps/server/src/memory/episodes/**
  - apps/server/src/memory/observations/**
  - apps/server/src/memory/pages/**
  - apps/server/src/memory/runs/schedule.ts
  - apps/server/src/memory/store/commit-memory.ts
  - apps/server/src/memory/units/**
---

Life processes messages, transcripts from voice, mail, notes and code commits through four layers: units, episodes, facts and pages. Code splits sources into units and validates model outputs, while AI models group units into episodes, extract facts with source quotes and update summary pages. Every layer stores references to the layer below it.

Memory processing pipeline across five layers: sources, units, episodes, facts and pages, tracing a plan change in a chat message.

1. Inputs arrive from all enabled sources: chats, transcripts from voice, mail, notes and code.
2. Code splits each source into units: one chat, recording or email thread on one day.
3. Deterministic rules drop noise such as promotions and login codes before any model runs.
4. An AI model reads the day's units and groups related ones into episodes.
5. An AI model extracts facts from each episode, each with an exact quote from its source.
6. Code verifies each quote against the source text and rejects any fact whose quote is missing.
7. During the nightly run, changed facts update the affected person and area pages.
8. Every page line cites its fact and source, keeping a traceable link to the original text.

## Storage layers

| Layer | File | Written by |
| --- | --- | --- |
| Units | `memory/units/YYYY-MM-DD.jsonl` | Code |
| Episodes | `memory/episodes/YYYY-MM-DD.jsonl` | One model call per day, or several when a day exceeds one call's size |
| Facts | `memory/observations/YYYY-MM.jsonl` | AI model, after quote verification |
| Pages | `memory/pages/` | AI model, only for lines whose underlying facts changed |

A unit references the original text without copying it. In the code, a fact is called an observation. Accepted facts are append-only and never edited; a newer fact supersedes an older one by appending a record to `memory/supersessions.jsonl`.

## Schedule

- Every 30 minutes: Life checks whether a day pass can run, requiring a succeeded nightly run and available AI quota. It extracts new facts and refreshes current-state summaries.
- From 05:00, once a day: the nightly run extracts new facts and refreshes current-state summaries, then updates pages and writing styles, generates the daily report and commits the memory to its local Git repository.

Both passes read the last 7 days so late-arriving recordings are included. Unchanged units are passed to the episode-grouping model as a single summary line instead of their full text.

## Validation rules

Code rejects the following outputs before writing them:

- A fact whose quote does not match the source text. Comparison ignores accents, letter case, whitespace, quotation mark styles, dashes, ellipses and ligatures such as æ.
- A page line that cites no known fact, duplicates another line or exceeds 45 words.
- A Git commit if the memory repository has a remote configured.

Quote verification confirms that the quoted text appears in the source, not that the statement is true or that the model interpreted it correctly.

## In the code

- `apps/server/src/memory/units/`: sources and units
- `apps/server/src/memory/episodes/`: day-level episode grouping
- `apps/server/src/memory/units/quote-check.ts`: quote verification

More detail: [Fact extraction](/docs/reference/how-it-works/facts) and [Page and situation generation](/docs/reference/how-it-works/pages).

## Privacy and security

- Reads: Messages, mail, notes, voice recordings and other enabled sources from the last 7 days.
- Stored: Units, episodes, facts and pages stay on the host as plain files in a local Git repository that Life refuses to commit to if a remote is configured. See [Storage and encryption](/docs/privacy-and-security/storage-and-encryption).
- Leaves your computer: Text of new and changed units, and facts used to write pages, are sent to the configured **Memory AI** provider with card numbers, IBANs and labelled secrets redacted. Photos and scanned PDFs in messages are sent once for description without that redaction filter. See [What leaves your computer](/docs/privacy-and-security/what-leaves-your-computer).
- Who approves: None. Memory processing runs automatically. The owner can [correct or delete](/docs/memory/correct-hide-or-delete) stored records.
- Turn it off: Set a source to **Off** in **Settings**, **Privacy**, **Data sources**. No single switch disables memory processing.
- Limits: Hiding a source from memory does not stop its text from being sent to the AI provider. Turning a source off retains facts already extracted from it.
