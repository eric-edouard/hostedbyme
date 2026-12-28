---
title: Who is who
description: How does Life know that a number, a chat name, an address and a voice are one person?
---

Life checks four sources in a fixed order, and the first one that knows a name decides. The result is worked out when something is read. It is not written into old facts.

A chat name, a voice, a phone number and an email address each go down the same four sources until one knows them: the owner’s word, the directory, contact cards, a model’s guess. All four read as Mia Moreau. A second account with the same name stays apart until the owner answers.

1. One person reaches Life under four different names.
2. The owner’s word is checked first. It knows Mimi, so nothing else is asked about that name.
3. Next, the directory, the owner’s list of people. It knows the voice.
4. Next, contact cards. One holds this number, written another way.
5. Last, a model’s guess. It counts only with a quote found in the messages.
6. The card and the directory share an address, so they are one Mia. The other names lead to her too.
7. Another account shares only the name, and its guess is weak. A fact depends on it, so Life asks.
8. The owner answers. One added line joins the two.
9. No old fact is rewritten. Each is matched to its person when it is read.

## The order of trust

| Source | File | Written by |
| --- | --- | --- |
| Owner's word | `memory/corrections.jsonl` | The owner's answers and corrections |
| Directory | `truth/` | The owner, or Life on the owner's words |
| Contact card | `memory/people-contacts.jsonl` | Code, at night, only for cards the messages need |
| Model's guess | `memory/people-inferred.jsonl` | The model that reads the day, after a quote check |

The owner's word can also rule a person out. Life then tries the next source.

A guess is used from confidence 0.5. From 0.85, Life no longer asks about it. A guess never enters the directory.

## What joins two records

- Phones join when the last 9 digits are equal.
- Email addresses join when they are equal, ignoring capital letters.
- Any other account id must be equal, ignoring capital letters. A Telegram id never matches a phone number.
- A contact card also joins the directory by full name, or by first name and birthday together.

If a card's name points to one person and its number to another, it joins neither, and Life asks. A name shared by two people in the directory decides nothing.

## Same name, nothing shared

A guess below 0.85 can have the same full name as someone else. Life asks about the pair only if a fact or an open matter depends on it. A surer guess stays apart without a question. The answer only adds lines:

| Answer | Line in `corrections.jsonl` |
| --- | --- |
| Same person | `same-person`, from one record to the other |
| Different | `not-this-person`, for each number or id of the guess |

## Why old facts follow

A fact keeps the person it was filed under and the name or number it came from. Each read passes both through the current sources. The list of people is cached until one of these files changes, so the next read uses the correction.

This does not make a model read the conversations again. A page already written keeps its text until its next update.

## In the code

- `apps/server/src/memory/people/name-reading.ts`: the order of trust
- `apps/server/src/memory/people/who.ts`: joining records
- `apps/server/src/memory/people/read-people.ts`: reading facts with today's people
- `apps/server/src/memory/people/same-person.ts`: possible duplicates
- `apps/server/src/memory/people/contact-people.ts`: contact cards

Privacy and security: what this reads, stores and sends, and how to turn it off, is in [People and organizations](/docs/memory/people-and-organizations#privacy-and-security).

More detail: [Who is who](/docs/reference/how-it-works/identity) and [Speaker recognition](/docs/reference/how-it-works/speakers).
