---
title: Device roles and permissions
description: What each paired device stores, how it connects to the host, and which routes its token allows.
code:
  - apps/mac/Sources/LifeApp/HelperUpdates.swift
  - apps/server/src/host/http/auth.ts
  - apps/server/src/host/connector/oauth.ts
  - apps/server/src/host/http/satellite-routes.ts
  - apps/server/src/host/watcher/satellite-runner.ts
  - apps/server/src/host/watcher/satellite-files.ts
  - apps/server/src/host/connector/second-mac.ts
---

One computer, the host, holds the memory and runs Life. Every other device connects with an access token whose claim determines which routes and actions the host accepts.

A second Mac sends photo metadata and a text description to the host and cannot read memory. Below, each device’s permissions by token claim: an agent app reads within a limit, ChatGPT or Claude uses memory tools, the Mac app also approves cards by tap, and the phone also unlocks a Mac, controls the screen and approves admin commands.

1. One computer, the host, stores memory and runs Life.
2. A second Mac sends photo metadata and text descriptions. It cannot read memory.
3. An app paired as an agent can only read within a size limit.
4. ChatGPT or Claude can call memory tools on the owner’s request.
5. The Mac app can use memory tools and approve cards by tap.
6. Only the phone can also unlock a Mac, control the screen or approve an admin command.
7. The token claim sets permissions. The host refuses any token carrying two claims.

## Device permissions

| Device | Token claim | Permissions | Transport |
| --- | --- | --- | --- |
| Phone | `phone` | Use memory tools, approve cards by tap, unlock a Mac, control the screen, approve an admin command | iroh |
| Mac app | `macApp` | Use memory tools, approve cards by tap | iroh |
| ChatGPT, Claude | none | Use memory tools on the owner's request | HTTPS |
| App paired as an agent | `agent` | Read within a size limit; owner-only tools are refused | HTTPS, or loopback on the host |
| Second Mac | `satellite` | Call `/satellite/*` routes only | HTTPS |

Token claims are mutually exclusive. `ownerTokens` refuses any token that carries more than one claim. A `satellite` token receives HTTP 403 on `/mcp`, and every other token receives HTTP 403 on `/satellite/*`.

The host signs each access token for 1 hour. A refresh token lasts 90 days from its last use.

## Storage by device

| Device | Stored data |
| --- | --- |
| Host | Memory, archive, recordings and keys |
| Phone | Connection key, tokens, a cache of displayed items, and recordings waiting to upload |
| Mac app | Connection key, tokens and a cache |
| Second Mac | Tokens, local photos, and a queue of up to 2,000 screen readings or 5 MiB (oldest entries are dropped when full) |
| Assistants (ChatGPT, Claude) | Data read by the assistant is sent to its provider; retention depends on that provider |

## Second Mac

The owner copies a pairing key starting with `LIFE1-` from the host. The key works once, expires after 5 minutes, and requires a host with an HTTPS address. Only one second Mac can be paired at a time; pairing a new one replaces the previous one.

| Route | Payload |
| --- | --- |
| `POST /satellite/photos` | Photo metadata (date, location, people's names, text in the photo) and descriptions generated on that Mac |
| `POST /satellite/photos/described` | Photo ids; the host returns which ids already have a description, never the description text |
| `POST /satellite/screen-words` | Up to 50 screen readings as text |
| `POST /satellite/heartbeat` | Device name, version, state and missing permissions, sent every 5 minutes; the host replies with its version and update-check setting |
| `GET /satellite/config` | Host name and collection settings |
| `GET /satellite/commands` | Read-only commands from the owner's agents, while **Files** is on; held up to 10 seconds |
| `POST /satellite/commands/:id` | One command's output, of any size, with its exit code and the end of its errors |

The photo and screen routes never carry a photo or a screenshot. Duplicate batches of screen text are ignored. Unknown fields in uploads are stripped, and a batch rejected because of a version mismatch stays in the queue.

**Files** is stored on the second Mac, and no host answer changes it. While it is on, an agent's `run_read_only_on_second_mac` call waits in the gateway's memory until the second Mac asks for work. The second Mac runs the command in a macOS sandbox that allows reading files, running programs and writing to one temporary folder, and refuses the network, other apps and the Keychain service. The output is saved as a file on the host, and the tool returns its path and the first 40,000 bytes of text. Only agents at full power have the tool.

When the host's version is newer and its update checks are on, the second Mac installs that release automatically from GitHub using Sparkle, which verifies the signature and refuses older versions.

## In the code

- `apps/server/src/host/http/auth.ts`: token claims and route authorization
- `apps/server/src/host/connector/oauth.ts`: pairing and token issuance
- `apps/server/src/host/http/satellite-routes.ts`: second Mac HTTP routes
- `apps/server/src/host/watcher/satellite-runner.ts`: second Mac upload client
- `apps/server/src/host/watcher/satellite-files.ts`: commands on the second Mac and their sandbox
- `apps/server/src/host/connector/second-mac.ts`: command queue on the host

Privacy and security: what each part reads, stores and sends, and how to turn it off:

- [Pair or remove a device](/docs/devices-and-connections/pair-or-remove-a-device#privacy-and-security)
- [Add a second Mac](/docs/devices-and-connections/add-a-second-mac#privacy-and-security)
- [Connect ChatGPT or Claude](/docs/devices-and-connections/connect-chatgpt-or-claude#privacy-and-security)
- [Unlock your Mac](/docs/control-your-computer/unlock-your-mac#privacy-and-security)
- [Screen and clipboard](/docs/control-your-computer/screen-and-clipboard#privacy-and-security)
- [Run as administrator](/docs/control-your-computer/run-as-administrator#privacy-and-security)
- [Agent limits and approvals](/docs/privacy-and-security/agent-limits-and-approvals)

More detail: [Assistant access](/docs/reference/how-it-works/assistant-access) and [Security and privacy](/docs/reference/how-it-works/security).
