# What leaves your computer

> Which services receive data, including usage and error reports, and how do I turn each one off?

Your memory stays on your computer. Life sends parts of it to the services below. Each table says what a service receives and how to stop it.

<!-- visual: what-leaves -->

## AI and speech

| Service | Receives | Default | Turn it off |
| --- | --- | --- | --- |
| Your AI provider: Claude, ChatGPT, OpenRouter or allmodels.io | Text from your sources, your questions, and files an answer needs | Off until you choose one in setup | Choose another provider, or turn off the feature that uses it |
| Cloud transcription: Microsoft, through OpenRouter | Audio, and words that help spell names | Off | Set transcription to run on your computer |

Life removes payment card numbers, IBANs and labelled secrets from the text it prepares for AI. The filter matches known patterns. It can miss a secret written another way, and it does not check images or PDFs.

## Messages and accounts

| Service | Receives | Default | Turn it off |
| --- | --- | --- | --- |
| Messaging networks you link | Your sign-in, and messages you approve | Off | Unlink the network |
| Google | Requests for your mail, calendar and contacts, and emails you approve | Off | Disconnect Google |
| 1Password | Requests for logins in the one vault you connect | Off | Disconnect 1Password |

## Your phone and Life's relays

| Service | Receives | Can it read your content? |
| --- | --- | --- |
| iroh relay | Encrypted traffic between your phone and computer, with IP addresses, times and volume | No |
| Web relay | Encrypted traffic to your web address, with IP addresses and volume | No |
| Push relay, Apple and Google | The type of notification and an ID. Your phone gets the text from your computer | No |
| Push relay and Apple, for Live Activities on iPhone | Your question, the current step, the first line of the answer and agent task titles | Yes |

To stop Live Activities, turn them off for Life in iPhone Settings.

## Updates and reports

| Service | Receives | Default | Turn it off |
| --- | --- | --- | --- |
| GitHub and Hugging Face | Your IP address, when Life checks for updates or downloads a model | On | **Updates** in **Settings** stops update checks |
| PostHog, in the EU | Error types, feature counts and setup steps, under random IDs. No content, names or email addresses | On | **Privacy**, **Usage and diagnostics** in **Settings** |

## What this list does not cover

An agent with full access can contact any service from your computer. So can a plugin you install. Life cannot list those requests in advance. See [Agent limits and approvals](agent-limits-and-approvals.md).

Next: [Storage and encryption](storage-and-encryption.md).
