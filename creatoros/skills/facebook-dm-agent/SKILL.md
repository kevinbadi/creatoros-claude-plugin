---
name: facebook-dm-agent
description: "Set up Chatty to answer Facebook Page messages (Messenger) automatically in the brand's voice: replies, links to offers, and keyword funnels (someone messages APP, they get the link). Use when the user says answer my Facebook messages, auto reply on Messenger, set up a Facebook DM agent, or reply to people who message my Page. Checks the Page, writes the instructions from Smarty, tests real-looking messages, turns it on after a yes, and shows how to watch what it sends."
metadata:
  version: "2"
  group: "Chatty"
  title: "Facebook DM Agent"
  beta: "true"
---

# Facebook DM Agent

Chatty answers messages sent to the connected Facebook Page for this workspace on its own, using the brand
memory, the user's instructions and keyword replies. Settings are per workspace.

If the plan has several workspaces, call `workspaces_list` first and ask which one, then pass `workspace=<id>` to every tool below.

## 1. Check the Page

1. `list_accounts` with `platform: "facebook"`. None: `get_connect_link` with `platform: "facebook"`, give the
   user the `auth_url` (they pick the Page at the end), and continue once it shows up.
2. `get_account_health` with its `account_id`. Anything that needs reconnecting: fix that first.

Facebook rules to tell the user: it's the Page's inbox (Messenger), not a personal profile. Meta allows normal
replies only within 24 hours of the person's last message, so an older thread won't get an automatic answer.

## 2. Read the brand

`smarty_get`: the voice (tone, use, avoid, examples), offers with links and DM keywords, FAQs and rules. If Smarty
isn't set up, offer the `smarty-brand-kit` skill first, or ask for the basics (what they sell, the main link, how
they talk).

## 3. Current settings

`chatty_get`: whether it's on, `platforms` (empty = every supported one), prompts, links and keywords, plus
`platforms_available` and the per-platform notes (read the Facebook one). `list_automations`: if a comment-to-DM
automation already answers DMs with the same keyword (`also_match_in_dms`), say so, so two things don't answer
the same message.

## 4. Draft the settings

- `message_prompt`: built from Smarty: who they are, what they sell, tone, what never to say, when to send a
  link, when to hand off to a human. Pages often get practical questions (hours, location, prices, booking):
  pull those answers from Smarty's FAQs.
- `links`: `[{ label, url }]` from Smarty's offers, using each offer's `trackedUrl` (the go.creatoros.ca/<site>/<name>
  link Smarty made for it, so every click is counted; Chatty adds `?s=chatty` itself). An offer with only `url`: make one
  with `links_create`. Keyword replies use the same tracked link with `?s=dm-<keyword>` added (e.g. `?s=dm-app`), so each
  funnel's clicks show separately in `links_stats`.
- `keywords`: `[{ keyword, reply }]` for funnels, e.g. `{ keyword: "APP", reply: "Here's the link: https://..." }`.
- `platforms`: the current list plus `facebook`. If it's empty (every platform), ask whether to keep it that way.
- `reply_to_messages: true`. Leave `reply_to_comments` as it is unless asked.

`keywords` replaces the whole list on save: send the existing keywords from `chatty_get` plus the new ones, never
only the new ones. Do the same for `links` and `platforms`.

Show the draft. On a yes, `chatty_update` with those fields, leaving `enabled` as it is.

## 5. Test

`chatty_test` with `kind: "message"` and 2 or 3 realistic messages for this Page, e.g. "are you open Sunday?",
the keyword, and a complaint. Show each draft (nothing is sent). Tune with `chatty_update` and test again.

## 6. Turn it on

Ask for an explicit yes: Chatty will answer Page messages automatically. Then `chatty_update` with
`enabled: true` and `reply_to_messages: true`. Confirm with `chatty_get`.

## 7. Watch it

`chatty_activity` (`limit`): the latest messages and what Chatty did (the reply, or why it skipped). Check after
the first day. Manual replies: `list_conversations` (`platform: "facebook"`), `list_messages`
(`conversation_id`, `account_id`), `send_message` (`conversation_id`, `account_id`, `message`) after the user
approves the text. Pause any time with `chatty_update` `enabled: false`.

The Messenger greeting and ice breakers (the buttons people see before they type) can be set through
`api_request` on `/v1/accounts/{acc_id}/messenger-greeting` and `/messenger-ice-breakers`, after a yes.

## 8. Work the inbox

For DMs a person (or you, the agent, on request) answers by hand. Show every message to the user and get a yes
before sending anything.

1. `inbox_unread_count` with `platform: "facebook"`: how many threads wait. Then `list_conversations` with
   `platform: "facebook"`, `unread: true` (`updated_since` gives only what changed since a time).
   Looking for someone: `inbox_search_conversations` with `query` (their name, username or words they wrote).
2. Open one: `inbox_get_conversation`, then `list_messages` (`conversation_id`, `account_id`). A file in a message:
   `inbox_attachment` gives a fresh link (the network's links expire).
3. Reply: `inbox_typing` while writing, then `send_message`, with a tracked link from Smarty's offers when a link helps (`trackedUrl` plus
   `?s=dm`). A quick ❤️ or 👍 instead of words: `inbox_react` (`message_id`, `emoji`).
4. `inbox_mark_read` once handled, so the unread count stays true. Done for good: `inbox_set_status` with
   `status: "archived"` (reversible; `inbox_delete_conversation` is not, so only on an explicit ask).
5. Message requests: `list_conversations` with `folder: "requests"`, then `inbox_accept_request` with the reply
   that accepts it (it is sent to them).
6. Write in their language and at a sensible hour: `inbox_messenger_contact` gives the person's language, time zone
   and gender when Meta shares them (any can be empty).
7. Labels (the Page's own, shown in Meta Business Suite): `inbox_labels` lists them, `inbox_label` with
   `action: "create" | "add" | "remove" | "delete"` manages them, e.g. label everyone who asked about pricing.
8. Another app on the Page (Meta Business Agent, a support tool): `inbox_handover` with `take` before answering so
   it stops replying, `release` or `pass` (`target_app_id`) to give the thread back, `request` to ask for it.
