---
title: Approve and send
description: How does Life send the text that was approved, and send it only once?
---

An approval names one version of one stored draft. Life records the attempt before it hands the message over, so a crash never leads to a second send.

One stored draft is shown on three screens. An approval names one version of it. The message then crosses from the computer to the network once, and how far it got decides the outcome. The example is a message to Mia, “See you at 8”.

1. An agent’s draft is stored once, for one chat.
2. Every screen shows the stored draft and names its version.
3. The owner changes 7 to 8. Another phone can still show 7.
4. Send on the other phone names the old version. Life refuses it.
5. Send in the chat names the stored version. Life records the approval.
6. Life records that the send has started, before it hands anything over.
7. Then come the last checks. A failure here is certain: nothing has left.
8. It is handed over once. Without confirmation, it may have gone.
9. The network or app confirms it. Only a certain “not sent” can be sent again.

## The record

Each draft is a list of events in `memory/requests-for-owner.jsonl`. Lines are added, never edited, and one lock covers each check and its write.

| Line | Meaning |
| --- | --- |
| `asked` | The draft, with its chat already fixed |
| `draft-edited` | The owner's own words |
| `answered` | The approval, with the versions it named |
| `send-started` | From here the message may leave |
| `sent` or `send-failed` | The outcome |

A version is 16 characters of a SHA-256 digest. It covers the text, the recipient, the files and the options. The draft alone has a second digest, which code compares again just before `send-started`.

## The last checks

After `send-started`, Life checks that the network can send and that every file still has its recorded digest. It also looks for new messages in the chat, but only for Life's own words sent from outside that chat. Email has no such check.

A failure here ends as “not sent”. Two sends to one chat never start together: the second waits.

## Three outcomes

| Outcome | What is known | What the owner can do |
| --- | --- | --- |
| Sent | The network, or the Messages app for iMessage, confirmed it | Undo, where the network allows it |
| Not sent | Nothing left the computer | Send again, with a new approval |
| Uncertain | No confirmation, or Life stopped during the send | Check in the messaging app |

Life never repeats a send by itself. If it stops just after `send-started`, the outcome is uncertain even when nothing left: the record cannot tell the difference.

A draft of several messages can stop in the middle. The messages that went stay sent. If the rest certainly did not go, they become a new draft.

## Who can approve

The owner's app approves, or an assistant the owner connected. An explicit request to send in Ask Life can also count as approval. These checks cover Life's own send. An agent with full access can reach other programs, and no code stops it from sending there.

## In the code

- `apps/server/src/memory/needs-owner/answer-submitted-request.ts`: the approval
- `apps/server/src/memory/owner-requests/owner-request-version.ts`: the versions
- `apps/server/src/memory/owner-requests/owner-request-send.ts`: one attempt, one outcome
- `apps/server/src/memory/owner-requests/draft-send.ts`: the last checks
- `apps/server/src/memory/owner-requests/send-outcome.ts`: what an outcome means

Privacy and security: what this reads, stores and sends, and how to turn it off, is in [Approve and send a message](/docs/messaging/approve-and-send-a-message#privacy-and-security).

More detail: [Draft, approval and one send](/docs/reference/how-it-works/approved-send) and [What an agent may do](/docs/reference/how-it-works/agent-limits).
