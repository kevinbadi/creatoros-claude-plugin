---
name: messenger-setup
description: "Set up what people see when they open a chat with the Facebook Page: the greeting before they type, tappable ice breaker questions, the Get Started button and the persistent menu, all written from the brand's offers and FAQs, plus answers wired to Chatty. Use when the user says set up my Messenger, Facebook chat welcome message, ice breakers, Messenger menu, or make my Page chat convert."
metadata:
  version: "1"
  group: "Chatty"
  title: "Messenger Setup"
  beta: "true"
---

# Messenger Setup

Turn the Page's chat into a front desk that routes people to the right offer.

If the plan has several workspaces, call `workspaces_list` first and ask which one, then pass `workspace=<id>` to every tool below.

## 1. Read what's there

`list_accounts` for the Facebook Page. `messenger_setup` with each `part` (`greeting`, `ice_breakers`,
`get_started`, `menu`) and no `value` shows the current setup.

## 2. Draft it from the brand

`smarty_get`: the pitch, offers, FAQs and voice. Then draft:
- **greeting** (under 160 characters): who they reached and what to ask, e.g. "Hey {{user_first_name}}! Ask us about
  memberships, class times or your first free session."
- **ice_breakers** (up to 4 questions people tap): the top questions from the FAQs and offers, each with a payload.
- **get_started**: a payload such as `GET_STARTED`.
- **menu**: up to 3 items: the main offer (its tracked link from `offers[].trackedUrl` + `?s=messenger`), FAQs,
  "Talk to a person".

## 3. Save after approval

`messenger_setup` with the `part` and `value`:
- greeting: `[{ "locale": "default", "text": "..." }]`
- ice_breakers: `[{ "locale": "default", "call_to_actions": [{ "question": "...", "payload": "PRICES" }] }]`
- get_started: `"GET_STARTED"`
- menu: Meta's `persistent_menu` array.

## 4. Answer the taps

Every ice breaker sends its question as a message: make sure Chatty answers them (`facebook-dm-agent`), or build a
`dm-flows` flow per question. Test by opening the Page chat as a visitor.
