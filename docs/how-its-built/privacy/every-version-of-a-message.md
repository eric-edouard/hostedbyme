---
title: Message version history
description: How Life archives every received version of a bridged chat message across edits and deletions.
code:
  - apps/server/src/host/processes/archive.ts
  - apps/server/src/sources/bridges/bridged-copy.ts
  - apps/server/src/sources/whatsapp/whatsapp-bridge-copy.ts
  - apps/server/src/sources/archive/archive-store.ts
  - apps/server/src/sources/archive/archived.ts
  - apps/server/src/host/bridges/bridges.ts
---

Chat apps display only the latest state of a message. Life's archive appends a new row for each message, edit and deletion event it receives from bridged chat networks, preserving earlier text.

Timeline with three rows: the chat app, the local Matrix server and Life’s archive. The chat app replaces each version with the next. The archive keeps every received version: original plan message, edited plan message, and deletion event.

1. The sender posts a plan message. The chat app shows version 1.
2. A bridge forwards it to Synapse on the host as event 4121.
3. Every 5 seconds, Life copies new events and saves its position.
4. The sender edits the message. The chat app replaces the text with version 2.
5. The edit arrives as event 4122, so the archive appends a second version.
6. The sender deletes the message. The chat app removes the text.
7. The deletion arrives as event 4125. The archive appends an empty deleted row while keeping both earlier versions.
8. Life displays the last non-deletion text with a deleted mark.
9. A message deleted before the host receives it is never archived.

## Event capture

1. A bridge receives each event as a linked device of the owner's account and forwards it to Synapse, a local Matrix server listening only on the host.
2. Synapse assigns a sequential number to each event. Life sets `redaction_retention_period: null` so Synapse keeps original text after a deletion.
3. The archive process copies events after its saved position every 5 seconds. Another process can request an immediate copy, at most once per second per network.

This covers WhatsApp, LINE, Instagram, Messenger, Telegram and LinkedIn. Each network has its own SQLite database in the archive.

## Stored rows by event

| Event | New row in `messages` |
| --- | --- |
| Message | Message text |
| Edit | Updated text, linked to the original message id |
| Deletion | Empty text, marked as deleted |

Readers select the last non-deletion version, with or without text, and attach the deletion mark. The Messaging page can also list all stored versions of an edited message.

## Crash recovery and batching

For most networks, a single database transaction saves the new rows and the updated position, so after a crash either both persist or neither does. Each pass reads up to 5,000 events and stops at the last position Synapse has published.

WhatsApp stores its position in a separate file and reads up to 500 events per pass. After a crash, Life checks whether the prepared rows were saved before continuing.

Unparseable events are logged and skipped.

## Limits

- Messages deleted before the bridge received them, such as while the host was off.
- Messages beyond the 500 per chat that a bridge requests after an interruption.
- View-once media and anything else a network does not send to a linked device.
- Earlier versions in iMessage and Apple Mail, which Life reads in place without archiving.

When the owner deletes a record from Life's memory, the archive keeps its rows. See [Memory deletion](/docs/how-its-built/privacy/deleting-a-memory).

## In the code

- `apps/server/src/host/processes/archive.ts`: 5-second copy loop
- `apps/server/src/sources/bridges/bridged-copy.ts`: event-to-version mapping and position tracking
- `apps/server/src/sources/whatsapp/whatsapp-bridge-copy.ts`: WhatsApp event copying and position tracking
- `apps/server/src/sources/archive/archive-store.ts`: tables and writes
- `apps/server/src/sources/archive/archived.ts`: displayed version selection

Privacy and security: what this reads, stores and sends, and how to turn it off, is in [Deleted and edited messages](/docs/messaging/deleted-and-edited-messages#privacy-and-security).

More detail: [Message collection](/docs/reference/how-it-works/messages-in).
