---
name: tiktok-dm-agent
description: "Set up Chatty to answer TikTok DMs automatically in the brand's voice: replies, links to offers, and keyword funnels (a comment reply says DM me APP, the person DMs APP, they get the link). Use when the user says answer my TikTok DMs, auto reply on TikTok, or set up a TikTok DM agent. Checks the account and its region, writes the instructions from Smarty, tests real-looking DMs, turns it on after a yes, and shows how to watch it."
metadata:
  version: "2"
  group: "Chatty"
  title: "TikTok DM Agent"
  beta: "true"
---

# TikTok DM Agent

Chatty answers TikTok DMs for this workspace on its own, using the brand memory, the user's instructions and
keyword replies. Settings are per workspace.

If the plan has several workspaces, call `workspaces_list` first and ask which one, then pass `workspace=<id>` to every tool below.

## TikTok rules (tell the user first)

- The person has to DM first. Chatty can only answer; it can't start a TikTok conversation.
- Not available in the EU / EEA, Switzerland or the UK. If the account is based there, stop here.
- The account must be connected through TikTok's current login. An account connected before fall 2026 needs to be
  reconnected once. A personal account works too.
- TikTok comments can't be answered by DM: a comment gets a public reply only. So the funnel is a public reply
  ("DM me APP") that sends people to the DMs, where Chatty answers with the link.

## 1. Check the account

1. `list_accounts` with `platform: "tiktok"`. None: `get_connect_link` with `platform: "tiktok"`, give the user the
   `auth_url`, and continue once it shows up.
2. `get_account_health` with its `account_id`. If it needs reconnecting, or the user connected it before fall
   2026, have them reconnect with `get_connect_link` (`platform: "tiktok"`).
3. Ask where the account is based (see the region rule).

## 2. Read the brand

`smarty_get`: voice, offers with links and DM keywords, FAQs, rules. Not set up: offer the `smarty-brand-kit`
skill first, or ask for the basics.

## 3. Current settings

`chatty_get`: whether it's on, `platforms` (empty = every supported one), prompts, links, keywords,
`platforms_available` and the per-platform notes (read the TikTok one).

## 4. Draft the settings

- `message_prompt`: from Smarty: who they are, what they sell, tone, what never to say, when to send a link,
  when to hand off to a human. Keep replies short and casual.
- `links`: `[{ label, url }]` from Smarty's offers, using each offer's `trackedUrl` (the go.creatoros.ca/<site>/<name>
  link Smarty made for it, so every click is counted; Chatty adds `?s=chatty` itself). An offer with only `url`: make one
  with `links_create`. Keyword replies use the same tracked link with `?s=dm-<keyword>` added (e.g. `?s=dm-app`), so each
  funnel's clicks show separately in `links_stats`.
- `keywords`: `[{ keyword, reply }]`, e.g. `{ keyword: "APP", reply: "Here it is: https://..." }`.
- `platforms`: the current list plus `tiktok`. If it's empty (every platform), ask whether to keep it that way.
- `reply_to_messages: true`.

`keywords` replaces the whole list on save: send the existing keywords from `chatty_get` plus the new ones, never
only the new ones. Do the same for `links` and `platforms`.

Show the draft. On a yes, `chatty_update` with those fields, leaving `enabled` as it is.

## 5. Test

`chatty_test` with `kind: "message"` and 2 or 3 realistic DMs, e.g. "APP", "where do I get this?", and a
random compliment. Show each draft (nothing is sent). Tune with `chatty_update` and test again.

## 6. Turn it on

Ask for an explicit yes: Chatty will answer TikTok DMs automatically. Then `chatty_update` with `enabled: true`
and `reply_to_messages: true`. Confirm with `chatty_get`.

## 7. Start the funnel

Run the `comment-reply-setup` skill so comments with the keyword get a public reply like "DM me APP for the
link". Chatty then answers the DM with the keyword reply.

## 8. Watch it

`chatty_activity` (`limit`): the latest DMs and what Chatty did (the reply, or why it skipped). Check after the
first day. Manual replies: `list_conversations` (`platform: "tiktok"`), `list_messages` (`conversation_id`,
`account_id`), `send_message` (`conversation_id`, `account_id`, `message`) after the user approves the text. Pause
with `chatty_update` `enabled: false`.

## 9. Work the inbox

For DMs a person (or you, the agent, on request) answers by hand. Show every message to the user and get a yes
before sending anything.

1. `inbox_unread_count` with `platform: "tiktok"`: how many threads wait. Then `list_conversations` with
   `platform: "tiktok"`, `unread: true` (`updated_since` gives only what changed since a time).
2. Open one: `inbox_get_conversation`, then `list_messages` (`conversation_id`, `account_id`). A file in a message:
   `inbox_attachment` gives a fresh link (the network's links expire).
3. Reply: `send_message`, with a tracked link from Smarty's offers when a link helps (`trackedUrl` plus
   `?s=dm`).
4. `inbox_mark_read` once handled, so the unread count stays true. Done for good: `inbox_set_status` with
   `status: "archived"` (reversible; `inbox_delete_conversation` is not, so only on an explicit ask).
