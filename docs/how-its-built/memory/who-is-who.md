---
title: Identity matching
description: Resolution of phone numbers, chat handles, email addresses and voice identities across four ranked sources.
code:
  - apps/server/src/memory/needs-owner/owner-request-context.ts
  - apps/server/src/memory/needs-owner/owner-request-model.ts
  - apps/server/src/memory/people/contact-people.ts
  - apps/server/src/memory/people/name-reading.ts
  - apps/server/src/memory/people/read-people.ts
  - apps/server/src/memory/people/same-person.ts
  - apps/server/src/memory/people/who.ts
---

Life maps each phone number, chat handle, email address or voice identifier to a person by checking four sources in a fixed priority order and taking the first match. Resolution runs at read time rather than rewriting stored facts.

Four identifiers for Person 1 (a chat handle, a voice ID, a phone number and an email address) are checked against four sources in order: owner corrections, directory, contact cards and model inference. All four resolve to Person 1. A second account sharing only the name stays separate until the owner confirms.

1. Four identifiers for Person 1 arrive from different sources.
2. Owner corrections are checked first; handle_1 matches, so lower sources are skipped.
3. The directory is checked next and matches the voice identity.
4. Contact cards are checked next and match the phone number by its last 9 digits.
5. Model inference is checked last and applies only when backed by a verified quote.
6. The directory and contact card share p1@example.org, merging all four identifiers into Person 1.
7. A second account shares only the name at 0.6 confidence; because a fact depends on it, Life asks.
8. The owner confirms they are the same person, appending one same-person line to corrections.
9. Stored facts are not rewritten; each is resolved to Person 1 when read.

## Source priority

| Source | File | Written by |
| --- | --- | --- |
| Owner corrections | `memory/corrections.jsonl` | The owner's answers and corrections |
| Directory | `truth/` | The owner, or Life on the owner's instruction |
| Contact cards | `memory/people-contacts.jsonl` | Code, nightly, only for cards referenced by messages |
| Model inference | `memory/people-inferred.jsonl` | The day-processing model, after quote verification |

An owner correction can also exclude a person, in which case Life continues to the next source.

A model inference is used starting at confidence 0.5. At 0.85 or above, Life stops asking for confirmation. Model inferences are never written to the directory.

## Record matching rules

- Phone numbers match when their last 9 digits are equal.
- Email addresses match when equal, case-insensitively.
- Other account IDs match when equal, case-insensitively. A Telegram ID never matches a phone number.
- Contact cards also match a directory entry by full name, or by first name and birthday together.

If a contact card's name matches one person and its phone number matches another, it is linked to neither and Life asks the owner. A name shared by two directory entries is not used to match.

## Name-only matches

When an unconfirmed model inference (at any confidence in use, including 0.85 or above) or an unfolded contact card shares a full name with another record and shares no identifier, Life asks the owner once whether they are the same person, with the distinguishing evidence, even when no open matter or stored fact depends on the pair. Undated duplicate questions sort below dated requests. The owner's answer appends to `memory/corrections.jsonl`, and the pair is never asked again:

| Answer | Record in `memory/corrections.jsonl` |
| --- | --- |
| Same person | `same-person`, linking one record to the other |
| Different | `not-this-person`, for each phone number or account ID on the inference |

## Read-time resolution

Each stored fact keeps its original person ID and source identifier. On read, Life resolves both through the current four sources. The resolved people index is cached until one of the source files changes, so the next read reflects any correction.

Resolution does not re-run AI models on past conversations. Existing pages keep their text until the next nightly page update.

## In the code

- `apps/server/src/memory/people/name-reading.ts`: source priority
- `apps/server/src/memory/people/who.ts`: record matching
- `apps/server/src/memory/people/read-people.ts`: read-time resolution
- `apps/server/src/memory/people/same-person.ts`: duplicate detection
- `apps/server/src/memory/people/contact-people.ts`: contact cards

Privacy and security: what this reads, stores and sends, and how to turn it off, is in [People and organizations](/docs/memory/people-and-organizations#privacy-and-security).

More detail: [Identity matching](/docs/reference/how-it-works/identity) and [Speaker identification](/docs/reference/how-it-works/speakers).
