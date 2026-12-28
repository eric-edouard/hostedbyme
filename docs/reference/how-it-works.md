---
title: How it works
description: The 35 mechanism pages, grouped by area.
code:
  - docs-site/src/content/docs/reference/how-it-works/*.md
---

Each page describes one mechanism step by step: what goes in, where each step runs and what comes out.

## Voice

| Mechanism | What it explains |
| --- | --- |
| [Hey Life](/docs/reference/how-it-works/hey-life) | Detects “Hey Life” on the pendant, transcribes via the Transcription fast track and Full recording transcription, and runs one request. |
| [Dictation](/docs/reference/how-it-works/dictation) | Transcribes speech into iPhone app text fields on device, falling back to the paired host when confidence is low. |
| [Recording transcription](/docs/reference/how-it-works/transcription) | Transfers pendant audio to the phone, selects speech, transcribes locally or via cloud, and stores timed conversations with speakers. |
| [Pendant connection](/docs/reference/how-it-works/pendant-link) | Connects the iPhone to a Limitless or Omi pendant over Bluetooth, drains stored audio safely, and recovers stalled links. |
| [Speaker identification](/docs/reference/how-it-works/speakers) | Separates voices in recordings, matches them against confirmed speaker profiles locally, and asks the owner to name unknown speakers. |

## Memory

| Mechanism | What it explains |
| --- | --- |
| [Fact extraction](/docs/reference/how-it-works/facts) | Reads the day's conversations with a model and stores short facts. Code keeps a fact only if its quote is found in the source. |
| [Message collection](/docs/reference/how-it-works/messages-in) | Collects messages from six chat bridges, Gmail, iMessage and Apple Mail. Bridges and Gmail are copied into local archives that preserve edits and deletions; iMessage and Apple Mail are read where they are. |
| [Chat file processing](/docs/reference/how-it-works/chat-files) | Extracts searchable text from chat photos, documents and voice notes once per file and attaches it to the message. |
| [Identity matching](/docs/reference/how-it-works/identity) | Maps phone numbers, chat handles, email addresses and voices to one person using a fixed trust order, and scores closeness. |
| [Page and situation generation](/docs/reference/how-it-works/pages) | Generates cited person and area pages nightly and short current situations every 30 minutes, checking every source in code. |
| [Deletion and correction](/docs/reference/how-it-works/deletion) | Hides what the owner deletes everywhere in Life, by adding one record. The original words stay in the source app, archive and backups. |
| [History import into memory](/docs/reference/how-it-works/history) | Imports older messages and exported archives into memory one week at a time, newest month first, within owner-set limits. |

## Decisions and actions

| Mechanism | What it explains |
| --- | --- |
| [Message triage and agent start](/docs/reference/how-it-works/attention) | Classifies messages and recordings with a tool-free model, then decides agent starts, access and cost limits in code. |
| [Matter tracking](/docs/reference/how-it-works/matters) | Tracks open outcomes for the owner from verified source quotes and updates or closes them until resolved. |
| [Question answering](/docs/reference/how-it-works/answer) | Processes a typed or spoken question on the phone into an answer with validated components and source links. |
| [Agent turns and waits](/docs/reference/how-it-works/agent-work) | Runs agent work in separate turns. Between turns no model runs; code waits for an event, a date or the owner. |
| [Notification timing](/docs/reference/how-it-works/notification-timing) | Decides with deterministic rules whether and when an owner request triggers a phone notification: now, later or never. |
| [Draft approval and sending](/docs/reference/how-it-works/approved-send) | Sends one draft into one chat after the owner or a connected assistant approves the exact version shown, once, and never repeats it. |
| [Writing style profiles](/docs/reference/how-it-works/writing-style) | Builds per-person and per-chat writing style profiles for drafts, and translates outgoing and incoming messages in other languages. |
| [Calendar events from plans](/docs/reference/how-it-works/calendar-plans) | Turns a confirmed plan from chat or email into a Google Calendar event, and keeps owner-deleted events deleted. |
| [To-do list](/docs/reference/how-it-works/to-do-list) | Syncs to-do items with Apple Reminders or Google Tasks and attributes each change to Life or the owner. |
| [Website sign-in](/docs/reference/how-it-works/website-sign-in) | The owner signs in to a website for one task. The agent can then read that site and is never given the password. |
| [Published pages](/docs/reference/how-it-works/published-pages) | An agent makes a web page, the owner asks to publish it, and the owner's own computer serves it at a stable link. |

## Security and privacy

| Mechanism | What it explains |
| --- | --- |
| [Security and privacy](/docs/reference/how-it-works/security) | Where the owner's data is stored, every kind of path out of the computer, and the protection on each path. |
| [Agent permissions](/docs/reference/how-it-works/agent-limits) | Gives each turn full or read-only access, keeps agents from writing as the owner to Life, and states what it cannot prevent. |
| [Notification privacy](/docs/reference/how-it-works/notification-privacy) | Sends only opaque IDs in standard pushes so the phone fetches text over an encrypted link; iPhone Live Activities send plain text. |
| [Screen text capture](/docs/reference/how-it-works/screen-words) | Stores new text from the front window locally and skips private windows. Read only for the owner's own requests. Off by default. |
| [Signed, verifiable releases](/docs/reference/how-it-works/releases) | Builds, signs, attests and publishes releases from verified commits, and lets users or the app verify each file. |

## Connection and operation

| Mechanism | What it explains |
| --- | --- |
| [Encrypted phone connection](/docs/reference/how-it-works/private-connection) | The phone reaches the owner’s computer from any network over an encrypted link that only a paired phone can open. |
| [Assistant access](/docs/reference/how-it-works/assistant-access) | Exposes Life to approved external assistants (Claude, ChatGPT and others) over a public address with end-to-end TLS. |
| [Computer control](/docs/reference/how-it-works/screen-control) | Streams the computer screen to a paired phone over the encrypted link and relays input while an indicator stays visible. |
| [Process supervision and recovery](/docs/reference/how-it-works/keep-running) | Supervises Life's background processes, restarts crashed services with backoff, manages sleep and resumes from saved positions. |
| [AI accounts and models](/docs/reference/how-it-works/ai-models) | Routes model calls to the owner's chosen AI provider, enforces spending and usage limits, and handles provider failures. |
| [App updates](/docs/reference/how-it-works/updates) | Installs a new version, copies each store before converting it, and never puts an old app back on converted data. |
| [Encrypted backups and restore](/docs/reference/how-it-works/backups) | Encrypts a daily copy of Life on the computer, stores it in a folder the owner chose, and restores it elsewhere. |

Next: [MCP tools](/docs/reference/mcp-tools).
