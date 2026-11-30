---
name: inbox-zero
description: "Clear the DM inbox: count what's waiting, sort every unread thread by what it needs (a sale, a question, a fan, spam), draft replies in the brand's voice, send the ones the user approves, then mark everything read and archive what's done. Use when the user says clear my DMs, inbox zero, what's waiting in my inbox, or help me catch up on messages."
metadata:
  version: "1"
  group: "Chatty"
  title: "Inbox Zero"
  beta: "true"
---

# Inbox Zero

Get the inbox to zero in one sitting, with the user approving every message that goes out.

If the plan has several workspaces, call `workspaces_list` first and ask which one, then pass `workspace=<id>` to every tool below.

## 1. What's waiting

`inbox_unread_count` (total, then per network with `platform`). `list_conversations` with `unread: true` (and
`folder: "requests"` on Facebook for message requests).

## 2. Sort it

Read each thread (`list_messages`) and put it in one bucket, with a one-line summary per thread:
- **Money**: asks about price, a product, a booking or a collab.
- **Questions**: needs an answer (FAQs from `smarty_get` cover most).
- **Fans**: compliments, reactions, thank-yous.
- **Spam / not worth an answer**.

Show the buckets with counts, money first.

## 3. Draft

`smarty_get` for the voice, FAQs and offers. Draft a reply per thread: short, human, one question back. When an offer
fits, use its tracked link (`offers[].trackedUrl` + `?s=dm`). Fans can get a reaction instead (`inbox_react`, ❤️).

## 4. Send what the user approves

Show the drafts by bucket; the user approves, edits or skips each (or a whole bucket). Then for each approved one:
`send_message`, then `inbox_mark_read`. Message requests are accepted with `inbox_accept_request` (the reply is the
acceptance).

## 5. Close out

Spam and finished threads: `inbox_set_status` `archived` (reversible). End with `inbox_unread_count` again and a
two-line recap (sent, archived, left for the user). If the same questions keep coming, suggest the matching Chatty
keyword or a DM agent skill.
