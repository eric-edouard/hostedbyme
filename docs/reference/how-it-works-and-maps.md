---
title: How it works and maps
description: Links to the interactive maps and the 35 mechanism pages.
---

Life publishes three interactive maps and 35 step-by-step mechanism pages generated from the same data.

## Interactive maps

- [Product map](https://eric-edouard.github.io/life/product.html): what Life can do.
- [Technical map](https://eric-edouard.github.io/life/technical.html): the parts of the code and how they connect.
- [How it works map](https://eric-edouard.github.io/life/how.html): all 35 mechanisms as interactive diagrams.

## Mechanisms

### Voice

| Mechanism | What it explains | Map |
| --- | --- | --- |
| [Hey Life](/docs/reference/how-it-works/hey-life) | Detects “Hey Life” on the pendant, transcribes via the Transcription fast track and Full recording transcription, and runs one request. | [Interactive map](https://eric-edouard.github.io/life/how.html#tour=0&v=n%3Ahey-life) |
| [Dictation](/docs/reference/how-it-works/dictation) | Transcribes speech into iPhone app text fields on device, falling back to the paired host when confidence is low. | [Interactive map](https://eric-edouard.github.io/life/how.html#tour=0&v=n%3Adictation) |
| [Recording transcription](/docs/reference/how-it-works/transcription) | Transfers pendant audio to the phone, selects speech, transcribes locally or via cloud, and stores timed conversations with speakers. | [Interactive map](https://eric-edouard.github.io/life/how.html#tour=0&v=n%3Atranscription) |
| [Pendant connection](/docs/reference/how-it-works/pendant-link) | Connects the iPhone to a Limitless or Omi pendant over Bluetooth, drains stored audio safely, and recovers stalled links. | [Interactive map](https://eric-edouard.github.io/life/how.html#tour=0&v=n%3Apendant-link) |
| [Speaker identification](/docs/reference/how-it-works/speakers) | Separates voices in recordings, matches them against confirmed speaker profiles locally, and asks the owner to name unknown speakers. | [Interactive map](https://eric-edouard.github.io/life/how.html#tour=0&v=n%3Aspeakers) |

### Memory

| Mechanism | What it explains | Map |
| --- | --- | --- |
| [Fact extraction](/docs/reference/how-it-works/facts) | Reads the day's conversations with a model and stores short facts. Code keeps a fact only if its quote is found in the source. | [Interactive map](https://eric-edouard.github.io/life/how.html#tour=0&v=n%3Afacts) |
| [Message collection](/docs/reference/how-it-works/messages-in) | Collects messages from six chat bridges, Gmail, iMessage and Apple Mail into local archives that preserve edits and deletions. | [Interactive map](https://eric-edouard.github.io/life/how.html#tour=0&v=n%3Amessages-in) |
| [Chat file processing](/docs/reference/how-it-works/chat-files) | Extracts searchable text from chat photos, documents and voice notes once per file and attaches it to the message. | [Interactive map](https://eric-edouard.github.io/life/how.html#tour=0&v=n%3Achat-files) |
| [Identity matching](/docs/reference/how-it-works/identity) | Maps phone numbers, chat handles, email addresses and voices to one person using a fixed trust order, and scores closeness. | [Interactive map](https://eric-edouard.github.io/life/how.html#tour=0&v=n%3Aidentity) |
| [Page and situation generation](/docs/reference/how-it-works/pages) | Generates cited person and area pages nightly and short current situations every 30 minutes, checking every source in code. | [Interactive map](https://eric-edouard.github.io/life/how.html#tour=0&v=n%3Apages) |
| [Deletion and correction](/docs/reference/how-it-works/deletion) | Hides what the owner deletes everywhere in Life, by adding one record. The original words stay in the source app, archive and backups. | [Interactive map](https://eric-edouard.github.io/life/how.html#tour=0&v=n%3Adeletion) |
| [History import into memory](/docs/reference/how-it-works/history) | Imports older messages and exported archives into memory one week at a time, newest month first, within owner-set limits. | [Interactive map](https://eric-edouard.github.io/life/how.html#tour=0&v=n%3Ahistory) |

### Decisions and actions

| Mechanism | What it explains | Map |
| --- | --- | --- |
| [Message triage and agent start](/docs/reference/how-it-works/attention) | Classifies messages and recordings with a tool-free model, then decides agent starts, access and cost limits in code. | [Interactive map](https://eric-edouard.github.io/life/how.html#tour=0&v=n%3Aattention) |
| [Matter tracking](/docs/reference/how-it-works/matters) | Tracks open outcomes for the owner from verified source quotes and updates or closes them until resolved. | [Interactive map](https://eric-edouard.github.io/life/how.html#tour=0&v=n%3Amatters) |
| [Question answering](/docs/reference/how-it-works/answer) | Processes a typed or spoken question on the phone into an answer with validated components and source links. | [Interactive map](https://eric-edouard.github.io/life/how.html#tour=0&v=n%3Aanswer) |
| [Agent turns and waits](/docs/reference/how-it-works/agent-work) | Runs agent work in separate turns. Between turns no model runs; code waits for an event, a date or the owner. | [Interactive map](https://eric-edouard.github.io/life/how.html#tour=0&v=n%3Aagent-work) |
| [Notification timing](/docs/reference/how-it-works/notification-timing) | Decides with deterministic rules whether and when an owner request triggers a phone notification: now, later or never. | [Interactive map](https://eric-edouard.github.io/life/how.html#tour=0&v=n%3Anotification-timing) |
| [Draft approval and sending](/docs/reference/how-it-works/approved-send) | Sends one draft into one chat after the owner or a connected assistant approves the exact version shown, once, and never repeats it. | [Interactive map](https://eric-edouard.github.io/life/how.html#tour=0&v=n%3Aapproved-send) |
| [Writing style profiles](/docs/reference/how-it-works/writing-style) | Builds per-person and per-chat writing style profiles for drafts, and translates outgoing and incoming messages in other languages. | [Interactive map](https://eric-edouard.github.io/life/how.html#tour=0&v=n%3Awriting-style) |
| [Calendar events from plans](/docs/reference/how-it-works/calendar-plans) | Turns a confirmed plan from chat or email into a Google Calendar event, and keeps owner-deleted events deleted. | [Interactive map](https://eric-edouard.github.io/life/how.html#tour=0&v=n%3Acalendar-plans) |
| [To-do list](/docs/reference/how-it-works/to-do-list) | Syncs to-do items with Apple Reminders or Google Tasks and attributes each change to Life or the owner. | [Interactive map](https://eric-edouard.github.io/life/how.html#tour=0&v=n%3Ato-do-list) |
| [Website sign-in](/docs/reference/how-it-works/website-sign-in) | The owner signs in to a website for one task. The agent can then read that site and is never given the password. | [Interactive map](https://eric-edouard.github.io/life/how.html#tour=0&v=n%3Awebsite-sign-in) |
| [Published pages](/docs/reference/how-it-works/published-pages) | An agent makes a web page, the owner asks to publish it, and the owner's own computer serves it at a stable link. | [Interactive map](https://eric-edouard.github.io/life/how.html#tour=0&v=n%3Apublished-pages) |

### Security and privacy

| Mechanism | What it explains | Map |
| --- | --- | --- |
| [Security and privacy](/docs/reference/how-it-works/security) | Where the owner's data is stored, every kind of path out of the computer, and the protection on each path. | [Interactive map](https://eric-edouard.github.io/life/how.html#tour=0&v=n%3Asecurity) |
| [Agent permissions](/docs/reference/how-it-works/agent-limits) | Gives each turn full or read-only access, keeps agents from writing as the owner to Life, and states what it cannot prevent. | [Interactive map](https://eric-edouard.github.io/life/how.html#tour=0&v=n%3Aagent-limits) |
| [Notification privacy](/docs/reference/how-it-works/notification-privacy) | Sends only opaque IDs in standard pushes so the phone fetches text over an encrypted link; iPhone Live Activities send plain text. | [Interactive map](https://eric-edouard.github.io/life/how.html#tour=0&v=n%3Anotification-privacy) |
| [Screen text capture](/docs/reference/how-it-works/screen-words) | Stores new text from the front window locally and skips private windows. Read only for the owner's own requests. Off by default. | [Interactive map](https://eric-edouard.github.io/life/how.html#tour=0&v=n%3Ascreen-words) |
| [Signed, verifiable releases](/docs/reference/how-it-works/releases) | Builds, signs, attests and publishes releases from verified commits, and lets users or the app verify each file. | [Interactive map](https://eric-edouard.github.io/life/how.html#tour=0&v=n%3Areleases) |

### Connection and operation

| Mechanism | What it explains | Map |
| --- | --- | --- |
| [Encrypted phone connection](/docs/reference/how-it-works/private-connection) | The phone reaches the owner’s computer from any network over an encrypted link that only a paired phone can open. | [Interactive map](https://eric-edouard.github.io/life/how.html#tour=0&v=n%3Aprivate-connection) |
| [Assistant access](/docs/reference/how-it-works/assistant-access) | Exposes Life to approved external assistants (Claude, ChatGPT and others) over a public address with end-to-end TLS. | [Interactive map](https://eric-edouard.github.io/life/how.html#tour=0&v=n%3Aassistant-access) |
| [Computer control](/docs/reference/how-it-works/screen-control) | Streams the computer screen to a paired phone over the encrypted link and relays input while an indicator stays visible. | [Interactive map](https://eric-edouard.github.io/life/how.html#tour=0&v=n%3Ascreen-control) |
| [Process supervision and recovery](/docs/reference/how-it-works/keep-running) | Supervises Life's background processes, restarts crashed services with backoff, manages sleep and resumes from saved positions. | [Interactive map](https://eric-edouard.github.io/life/how.html#tour=0&v=n%3Akeep-running) |
| [AI accounts and models](/docs/reference/how-it-works/ai-models) | Routes model calls to the owner's chosen AI provider, enforces spending and usage limits, and handles provider failures. | [Interactive map](https://eric-edouard.github.io/life/how.html#tour=0&v=n%3Aai-models) |
| [App updates](/docs/reference/how-it-works/updates) | Installs a new version, copies each store before converting it, and never puts an old app back on converted data. | [Interactive map](https://eric-edouard.github.io/life/how.html#tour=0&v=n%3Aupdates) |
| [Encrypted backups and restore](/docs/reference/how-it-works/backups) | Encrypts a daily copy of Life on the computer, stores it in a folder the owner chose, and restores it elsewhere. | [Interactive map](https://eric-edouard.github.io/life/how.html#tour=0&v=n%3Abackups) |

Next: [MCP tools](/docs/reference/mcp-tools).
