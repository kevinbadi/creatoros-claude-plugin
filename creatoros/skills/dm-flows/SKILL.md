---
name: dm-flows
description: "Build a branching DM conversation on Instagram, Facebook, WhatsApp, TikTok or X: when someone messages a keyword (or comments, mentions you in a story, reacts, comes from an ad), send a message, wait for their reply, branch on what they said, tag them, enroll them in a sequence, call a webhook or hand off to a person. Use when the user says DM funnel, chatbot, ManyChat-style flow, conversation flow, qualify leads in DMs, or if someone messages X then Y. Builds it as a draft, tests it in a real conversation, turns it on after a yes, and reads each run step by step."
metadata:
  version: "1"
  group: "Automations"
  title: "DM Flows"
  beta: "true"
---

# DM Flows

A DM flow is a graph: one trigger node, then steps joined by edges. Node types: `trigger` (inbound_message with
keywords, comment, story_mention, reaction, referral, lead_received, api_call), `send_message`, `wait_for_reply`,
`condition`, `delay`, `a_b_split`, `set_variable`, `set_field`, `add_tag`, `remove_tag`, `enroll_sequence`, `webhook`,
`handoff`, `end`. Every text supports `{{variable}}` (e.g. `{{first_name}}`, `{{lastMessage}}`). AI and phone-call
steps aren't available; for AI answers use Chatty, for a call use a `webhook` step.

Simpler needs: one keyword, one reply with a link is a comment-to-DM automation (`comment-to-dm`) or a Chatty
keyword. Use a flow when the conversation branches.

If the plan has several workspaces, call `workspaces_list` first and ask which one, then pass `workspace=<id>` to every tool below.

## 1. Plan it with the user

`list_accounts`: pick the account (one flow per account). `smarty_get`: the voice, offers and their tracked links
(`offers[].trackedUrl`, add `?s=dm-flow`), FAQs. Then write the conversation as a short outline the user approves,
e.g. keyword "GUIDE" -> ask what they need help with -> wait 24 h for a reply -> branch: mentions price -> send the
offer link; anything else -> send the free guide and tag `lead`; no reply -> one nudge, then end.

## 2. Build it as a draft

`dm_flows_create` with `account_id`, `name`, `platform`, `nodes` ({ id, type, config }) and `edges`
({ id, source, target, sourceHandle }). `sourceHandle` picks a branch: a condition rule's id or `default`, `reply` /
`timeout` after `wait_for_reply`. Node configs: https://www.creatoros.ca/docs/api/dm-flows. It's saved as a draft.

## 3. Test it in a real conversation

`dm_flows_start` with the `workflow_id`, a `conversation_id` of the owner's own test chat (or `to` for WhatsApp) and
`text` as the message that starts it. It sends real messages, so only to the owner's test account, after a yes. Then
`dm_flows_runs` and `dm_flows_run_timeline` (`execution_id`) show every node it passed, what it sent and where it
ended. Fix with `dm_flows_update` (each save is a new version) and test again.

## 4. Turn it on

Explicit yes first: from now on everyone who triggers it gets these messages. `dm_flows_set_status` with
`status: "active"`. Pause the same way.

## 5. Watch and change it

- `dm_flows_list`: every flow with run stats. `dm_flows_runs` + `dm_flows_run_timeline` for who went where.
- Before a big change, `dm_flows_duplicate` and edit the copy.
- A change went wrong: `dm_flows_versions` lists every saved version, `dm_flows_restore_version` puts one back.
- Started from your own app: a flow with an `api_call` trigger runs with `dm_flows_start` and `api_trigger: true`
  for a `conversation_id`, `contact_id` or `to`, with `variables`.
