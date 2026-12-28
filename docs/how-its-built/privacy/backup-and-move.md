---
title: Backup and move
description: How does an encrypted copy of Life reach another computer when the cloud folder never holds the key?
---

Life encrypts its backup on the computer before it writes it to a cloud folder. A move also writes a small readable record of which computer is active, without names or secrets. The key takes another path, through the owner, and the two meet again on the computer that restores.

Two paths from an old computer to a new one. Every day, encrypted copies go into the cloud folder. The backup key goes through the owner and never enters that folder. For a move, one more record goes along, the old computer stops and the new one becomes active. The example is one memory, “Dinner with Mia”.

1. Once a day, Life copies the memory, chats, settings, agent work and recordings.
2. Search indexes, most sign-ins and the backup key stay out of the copy.
3. The key encrypts the copy on the computer, before anything reaches the folder.
4. The cloud folder receives encrypted parts. The key goes to the owner instead.
5. Life reads back 5% of the folder after each memory backup, and on Sundays after recordings.
6. For a move, the old computer stops, then makes a last backup with a handoff record.
7. On the new computer, the owner supplies the key.
8. Life decrypts the copy and verifies every file before it moves them into place.
9. Life rebuilds the indexes, and the owner signs in again. A small readable file in the folder names the active computer.

## What is written

All of it goes into one [restic](https://restic.net) repository, `Life backup/restic`, inside the folder the owner chose.

| Snapshot | Written by | Holds |
| --- | --- | --- |
| `life` | The nightly process, once a day | Memory with its history, settings, chat archive, agent work |
| `voice` | The voice server, in its own daily run | Voice database and audio |
| `move-handoff` | A planned move only | A transfer voucher for the web address, access of paired assistants, the OpenRouter key |

The `life` copy carries a `manifest.json` with the size and SHA-256 digest of every file. It names the sign-ins that were left out, never their values.

## Where the key is

The key is 32 random bytes in `backup.key`, readable only by the owner's computer account. Life never writes it to the backup. The owner saves a copy, or iCloud Keychain holds it when the backup starts on an iPhone. If the computer is lost and no copy was saved, nobody can read the backup.

## Checks and limits

- The backup runs after the nightly work, or from 09:00, with 3 tries a day.
- A project file that cannot be read is skipped and listed. If the backup itself is partial, the snapshot is not marked `complete`. A restore uses the newest complete snapshot.
- Each complete `life` snapshot is followed by a check of 5% of the repository. The `voice` run does this on Sundays. A failed check is recorded, but the snapshot stays `complete`.
- Life keeps 14 daily, 8 weekly and 24 monthly `life` snapshots, and the same for `voice`.
- A restore needs an empty installation, or one that was stopped for a move. One wrong digest or count stops it, and nothing is changed.

## One active computer

A planned move writes `move-parked.json` on the old computer, which keeps its programs stopped. It also writes `active-host.json` beside the repository. The new computer marks itself active there, and the old one then refuses to resume.

This file exists only after a first move or a restore. Before that, setup cannot tell that another computer still runs Life. A running computer does not check it either, so the owner must stop it.

## In the code

- `apps/server/src/host/backups/export.ts`: what is copied and left out
- `apps/server/src/host/backups/backup.ts`: the daily snapshot and its check
- `apps/server/src/host/backups/move.ts` and `move-restore.ts`: stop, resume and restore
- `apps/server/src/host/backups/move-lease.ts`: which computer is active
- `apps/server/src/memory/derived-stores.ts`: what is rebuilt

Privacy and security: what this reads, stores and sends, and how to turn it off, is in [Back up and restore](/docs/maintenance/back-up-and-restore#privacy-and-security) and [Move to a new computer](/docs/maintenance/move-to-a-new-computer#privacy-and-security).

More detail: [Encrypted backups and restore](/docs/reference/how-it-works/backups). To do it: [Move to a new computer](/docs/maintenance/move-to-a-new-computer).
