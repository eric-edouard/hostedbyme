---
title: MCP tools
description: Which tools exist, and which ones can write? Generated from code.
---

An assistant connected with owner access, such as ChatGPT or Claude, counts as you: it can read your memory, change settings, answer cards, and use `ask_life` to start agents or send a message in your name. It cannot call the tools under Life apps only, or approve unlocking, administrator commands or website sign-ins. See [Agent limits and approvals](/docs-preview/privacy-and-security/agent-limits-and-approvals).

Life's connector exposes 66 built-in MCP tools on `/mcp`. Tools that run only inside Life's own agent turns are not listed here.

## Search and read

| Tool | What it does | Access | Who may call it |
| --- | --- | --- | --- |
| `search` | Search your chats, mail, notes, recordings, screen words and memory by topic or date. | Reads | Owner's assistant, registered agent, Life apps |
| `fetch` | Open a cited message, conversation, fact, matter, payment or file by its reference. | Reads | Owner's assistant, registered agent, Life apps |
| `read_day` | Read everything due or recorded on a single day, including to-dos, events and chats. | Reads | Owner's assistant, registered agent, Life apps |
| `read_current_situation` | Read Life's current summary of where your life stands right now. | Reads | Owner's assistant, registered agent, Life apps |
| `read_people_and_organizations` | Look up who someone is to you, how you write to them and open matters. | Reads | Owner's assistant, registered agent, Life apps |
| `read_area_page_by_area_or_project` | Read Life's summary page and recent facts for one life area or project. | Reads | Owner's assistant, registered agent, Life apps |
| `read_places_visited` | Read where your phone recorded you visiting, with recordings from each stay. | Reads | Owner's assistant, registered agent, Life apps |
| `read_observation` | Inspect one stored fact with its source quote, status and corrections. | Reads | Owner's assistant, registered agent, Life apps |
| `read_people_and_organization_pictures` | Fetch contact and organization profile pictures by image reference. | Reads | Owner's assistant, Life apps |
| `search_phone` | Search across matters, projects, mail, notes, photos, voice transcripts and screen words. | Reads | Owner's assistant, Life apps |
| `read_life_calendar_appointment` | Read details of one calendar appointment that Life added for you. | Reads | Owner's assistant, registered agent, Life apps |
| `read_next_calendar_event` | Read your next upcoming calendar event. | Reads | Owner's assistant, Life apps |
| `read_payments` | Read recorded bank and wallet payments with totals by category, event and person. | Reads | Owner's assistant, registered agent, Life apps |
| `read_events_since_cursor` | Poll for new messages, calls, payments, arrivals or card answers since your last cursor. | Reads | Owner's assistant, registered agent, Life apps |
| `correct_memory` | Mark a remembered fact wrong or outdated, update a matter, or fix speaker names. | Writes | Owner's assistant, registered agent, Life apps |
| `delete_from_memory` | Hide chosen items across Life after a preview; originals and backups remain untouched. | Writes | Owner's assistant, Life apps |
| `save_owner_words_to_memory` | Append words you asked Life to remember; partly reversible, only hideable later. | Writes | Owner's assistant, Life apps |

## Matters and to-dos

| Tool | What it does | Access | Who may call it |
| --- | --- | --- | --- |
| `read_matters` | List your running matters in priority order, with status, goal and next step. | Reads | Owner's assistant, registered agent, Life apps |
| `read_matter` | Read one matter's timeline, open requests, linked people and agent activity. | Reads | Owner's assistant, registered agent, Life apps |
| `read_pending_owner_requests` | List cards currently waiting for your decision, reply or approval. | Reads | Owner's assistant, registered agent, Life apps |
| `answer_request_for_owner` | Record your answer to a pending card; can send an approved draft or run an action. | Writes | Owner's assistant, Life apps |
| `read_open_todo_items` | List your open to-do items and sections from your linked to-do list. | Reads | Owner's assistant, registered agent, Life apps |
| `submit_request_for_owner` | Create an approval card in your app; sends nothing until you answer it. | Writes | Owner's assistant, registered agent, Life apps |
| `change_todo_item` | Add, edit, complete or remove an item in your linked to-do list. | Writes | Owner's assistant, registered agent, Life apps |
| `remove_or_restore_life_appointment` | Remove or restore a calendar appointment that Life added. | Writes | Owner's assistant, Life apps |

## Messages

| Tool | What it does | Access | Who may call it |
| --- | --- | --- | --- |
| `read_chat_history` | Read messages in order for one person or chat, including deleted messages. | Reads | Owner's assistant, registered agent, Life apps |
| `read_chat_list` | List your chats across connected messaging networks. | Reads | Owner's assistant, Life apps |
| `read_messaging_chat_page` | Read one page of messages for a chat or merged across one person's chats. | Reads | Owner's assistant, Life apps |
| `read_message_versions` | Read previous versions of an edited chat message, oldest first. | Reads | Owner's assistant, Life apps |
| `adapt_message_to_chat_language` | Translate your draft into a chat's language in your writing style without sending. | Reads | Owner's assistant, Life apps |
| `read_voice_note_transcript` | Read the timestamped transcript of a voice note. | Reads | Owner's assistant, Life apps |
| `search_chat_messages` | Search text inside your chat messages. | Reads | Owner's assistant, Life apps |
| `change_local_chat_state` | Pin, mute, archive or hide a chat inside Life only. | Writes | Owner's assistant, Life apps |

## Settings and devices

| Tool | What it does | Access | Who may call it |
| --- | --- | --- | --- |
| `read_life_status` | Check whether Life is running, how fresh memory is and what runs next. | Reads | Owner's assistant, registered agent, Life apps |
| `read_processing_runs` | Read recent nightly and backfill processing runs and errors for troubleshooting. | Reads | Owner's assistant, registered agent, Life apps |
| `read_memory_changes` | Read recent memory changes since a cursor for troubleshooting. | Reads | Owner's assistant, registered agent, Life apps |
| `read_action_log` | Read the log of actions Life took on your word, newest first. | Reads | Owner's assistant, registered agent, Life apps |
| `read_integrations` | List available sources and integrations with their current setup state. | Reads | Owner's assistant, Life apps |
| `read_hey_life_readiness` | Check Hey Life wake counts, voice reachability and missed wake turns. | Reads | Owner's assistant, Life apps |
| `read_system_resource_samples` | Read the last hour of CPU, memory, power and thermal samples on your computer. | Reads | Owner's assistant, Life apps |
| `read_screen_words_today` | List the apps and window titles Life read on your screen today, without page text. | Reads | Owner's assistant, Life apps |
| `read_settings` | Read your current Life settings, defaults and setup steps. | Reads | Owner's assistant, registered agent, Life apps |
| `read_design_catalog` | Read current display settings for thread text, spacing and message bubbles. | Reads | Owner's assistant, registered agent, Life apps |
| `read_model_spending` | Read your AI usage and spending for a month by day, provider and matter. | Reads | Owner's assistant, Life apps |
| `read_connected_lives` | Read other people's Life instances connected to yours and their exchanges. | Reads | Owner's assistant, Life apps |
| `request_owner_face_id` | Ask your phone or Mac app for a biometric identity check; changes no stored data. | Writes | Owner's assistant, registered agent, Life apps |
| `ask_owner_to_unlock_host` | Ask your phone to unlock your Mac with biometrics; unlocking is not undone by Life. | Writes | Owner's assistant, registered agent, Life apps |
| `change_setting` | Change Life settings on your word; some changes require a confirming tap. | Writes | Owner's assistant, Life apps |
| `change_directory_entry` | Add, edit or remove a person, organization, project, area or goal in your directory. | Writes | Owner's assistant, Life apps |
| `change_design` | Change, reset or undo display design settings. | Writes | Owner's assistant, Life apps |
| `open_mac_setup_step` | Open a macOS setup or permission window on your Mac; changes no data itself. | Writes | Owner's assistant, Life apps |
| `revoke_paired_app` | Revoke a paired phone or assistant; needs a confirming tap in your phone or Mac app. | Writes | Owner's assistant, Life apps |

## Agents

| Tool | What it does | Access | Who may call it |
| --- | --- | --- | --- |
| `read_life_conversation` | Read your conversation thread with Ask Life and its open cards. | Reads | Owner's assistant, Life apps |
| `read_registered_agents` | List your registered agents, their status, model, spending and what they wait on. | Reads | Owner's assistant, registered agent, Life apps |
| `read_agent_work` | Read what your background agents are working on right now. | Reads | Owner's assistant, Life apps |
| `ask_life` | Send a request to Ask Life; can start agents or send a message at once. | Writes | Owner's assistant, Life apps |
| `read_instructions` | Read your active standing instructions for how Life and its agents behave. | Reads | Owner's assistant, registered agent, Life apps |
| `change_registered_agent` | Start, stop, resume, rename, change model or reassign one of your registered agents. | Writes | Owner's assistant, Life apps |
| `apply_owner_instruction` | Add, update or end a standing instruction for Life and its agents. | Writes | Owner's assistant, Life apps |

## Life apps only

| Tool | What it does | Access | Who may call it |
| --- | --- | --- | --- |
| `read_hey_life_request_end` | Check where a live Hey Life spoken request ends while your phone listens. | Reads | Life phone app only |
| `act_in_chat` | Unreact, unsend, mark read or send typing status in a chat from your app. | Writes | Life apps only |
| `reconnect_messaging_network` | Reconnect a messaging network bridge from your phone or Mac app. | Writes | Life apps only |
| `mint_pairing_code` | Create a one-use code for connecting an assistant. A phone needs the QR code on the computer. | Writes | Life apps only |
| `manage_connected_life` | Connect, pause, unlink or send exchanges with another person's Life. | Writes | Life apps only |
| `sleep_host` | Put your computer to sleep immediately from your phone or Mac app. | Writes | Life apps only |
| `change_ai_account` | Update AI account usage access, saved limit resets or OpenRouter settings. | Writes | Life apps only |

## Events and plugin tools

- The connector also registers the MCP Events extension (`events/list`, `events/poll`, `events/stream`) for clients that support it. Clients that do not can call `read_events_since_cursor`.
- Enabled plugins can add read-only tools and card-gated action proposals prefixed `<plugin_id>_`. They cannot shadow built-in tools.

Next: [Plugin API](/docs-preview/reference/plugin-api).
