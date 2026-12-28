---
title: A recording becomes a transcript
description: How does sound from the pendant become words with a speaker and a time?
---

The phone removes long silences before the sound is transcribed, so a second in the sound is no longer a second on the clock. Life keeps a map between the two and uses it to put every word back.

One minute of sound with a long silence is cut to 24 seconds, read by three models on the computer, and put back on the clock. The followed turn is Mia saying “I booked it for eight” in Japanese at 19:02:38. The owner’s setting here is “on this computer and cloud”.

1. The pendant stores sound in numbered pages.
2. The phone saves each page to disk. Only then may the pendant erase it.
3. The phone finds the seconds with speech and leaves out the long silences.
4. The computer joins what is left into one block. A map keeps the clock times.
5. One model marks who speaks when.
6. If the cloud is allowed, a second model names the language of longer turns.
7. A third writes the words. It has no Japanese, so one turn is wrong.
8. Only that turn goes to the cloud, with spelling hints. New words replace the wrong ones.
9. The map turns block seconds back into clock time, and the transcript is stored.

The figure shows the setting "on this computer and cloud", because all three models take part in it.

## Who does what

| Process | Work | What it stores |
| --- | --- | --- |
| Pendant | Records Opus sound in numbered pages | Pages, until the phone confirms them |
| iPhone app | Copies pages, selects speech, uploads pieces | Pages on disk, then speech pieces |
| Voice server | Joins blocks, routes turns, saves the transcript | One SQLite file and an audio folder |
| Speech service | Runs the local models | No sound and no voice measurement |

With an Android phone, the voice server selects the speech.

The phone confirms only an unbroken run of pages that are on disk, recorded as missing, or kept as raw bytes. The pendant erases up to that number.

## Which model hears what

| Setting | On the computer | In the cloud |
| --- | --- | --- |
| This computer (default) | Speakers and words | Nothing |
| This computer and cloud | Speakers, languages and words | Turns of 1 second or more in another language, with up to 100 spelling hints such as names |
| Cloud | Nothing | The whole block, with the same hints |

English, French, German, Spanish, Italian and Portuguese count as local. By default the language model does not run, and other languages keep Parakeet's words, which can be wrong. Both cloud settings also need the host's permission and an OpenRouter key.

## Exact limits

- **Speech:** Silero or Apple's sound classifier must hear it. Sound that neither could check is kept too. One second is kept on each side, and gaps under 3 seconds stay.
- **Upload:** a piece ends at a pause, at “Hey Life” or a button press, at a quiet second after 60 seconds, or at 90 seconds of speech.
- **Block:** at 2 minutes of speech, it is split at the widest gap after 90 seconds. It also closes at a 5-second pause once it holds 1 minute, 30 seconds after the last speech, or when a request ends. Separate pieces of sound are 0.4 seconds apart in it.
- **Conversation:** 5 minutes without speech ends it.

## When it fails

- A failed block is tried three times, then marked failed. Sound that cannot be read fails at once, and a busy service is waited for. The sound stays.
- A local failure never sends sound to the cloud.
- A cloud request that may have been billed is never repeated. Its turns can stay without words.

## In the code

- `apps/ios/Kit/Sources/SourceStore/SourceStore.swift`: `ackableIndex`, what the pendant may erase
- `apps/ios/Kit/Sources/Timeline/Activity.swift`: which sound is kept
- `apps/voice-server/src/cut/cutter.ts`: when a block closes
- `apps/voice-identity/app.py`: the local models
- `apps/voice-server/src/transcribe/route-turns.ts`: which turns leave, and the merge
- `apps/voice-server/src/transcribe/transcript.ts`: `captureMillis`, from block seconds to the clock

Privacy and security: what this reads, stores and sends, and how to turn it off, is in [Transcription and speakers](/docs/voice-and-recordings/transcription-and-speakers#privacy-and-security).

More detail: [Transcription](/docs/reference/how-it-works/transcription) and [Connection to the pendant](/docs/reference/how-it-works/pendant-link).
