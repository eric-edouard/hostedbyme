---
title: One layer, any provider
description: What happens to an agent's work when its AI provider changes?
---

Life stores the work. The embedded T3 server runs the session. Claude, Codex or Pi can therefore be replaced without losing the assignment. A change of provider is a handover between two sessions, not a live transfer of one.

Life stores the work. The embedded T3 server runs one session for it, and a switch replaces the provider: Claude ends, one transaction, Codex begins. The notes are the way from one to the other. The example is a flight for Mia.

1. Life stores the work and the agent’s notes.
2. T3 runs Claude’s session. Claude saves what must last in the notes.
3. The owner asks for Codex. A running turn has 10 minutes to finish.
4. One transaction changes the provider. No session runs at that moment.
5. Codex starts from the matter, the notes and the files.
6. Claude’s conversation is not copied. What was only said there can be lost.
7. If there is work and Codex has not begun it after 30 minutes, the change is undone.

## Who holds what

| Part | Holds |
| --- | --- |
| Life's agent service | Agents, assignments, turns, waits, cost and moves, in `agent-service.sqlite` |
| Life's memory | The matter and its working notes, in `matter-log.jsonl`; drafts and questions, in `requests-for-owner.jsonl` |
| Embedded T3 server | The session, its history, streaming, tool calls and usage. It listens on this computer only |
| Provider | The model and the account that answer |

Life calls every provider through one interface, `Runtime`. If the chosen account cannot run, the turn is refused with a reason. Life does not choose another provider in its place.

## The switch

The owner's request becomes one row in the `move` table. It moves a whole agent to another provider, or one matter to another agent. The same two limits apply to both:

- **10 minutes to finish**, counted from the request. A turn still running then is stopped.
- **30 minutes to begin**, counted from the commit, or from the first assignment opened after it. If the first turn fails before it begins, or does not begin in time, one transaction restores the old provider and session, or the matter's old agent. A reopened session that fails is first replaced by a fresh one.

For a whole agent, Life waits until T3 reports the old session as stopped. One agent never has two sessions using its tools.

The new session receives the matter, the working notes, the current waits, unread events and open requests. If it works with files, it is told to check them first, because they are newer than any note.

## What does not move

The old conversation is not copied. The new session gets a link to it, when there is one. A finding that the agent never saved in its notes, the matter or a file can be lost.

If the owner switches back within 24 hours, Life tries to reopen the old session. An agent with no work to run has no 30 minute limit until it has some.

## In the code

- `apps/server/src/agent-service/moves/agent-moves.ts`: the commit, the limits and the way back
- `apps/server/src/agent-service/moves/moved-lines.ts`: what the new session is told
- `apps/server/src/agent-service/assignments/agent-packet.ts`: what a new session starts from
- `apps/server/src/agent-service/contracts/contract.ts`: the `Runtime` interface
- `apps/server/src/agent-service/runtimes/t3/`: the T3 server and its client

Privacy and security: what this reads, stores and sends, and how to turn it off, is in [AI models and spending](/docs/agents-and-ai/ai-models-and-spending#privacy-and-security).

More detail: [How an agent works and waits](/docs/reference/how-it-works/agent-work) and [What an agent may do](/docs/reference/how-it-works/agent-limits).
