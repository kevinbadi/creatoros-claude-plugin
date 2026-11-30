---
name: whatsapp-broadcast
description: "Send a WhatsApp broadcast to the user's contacts: pick or create an approved template, choose the audience by tag, check the size and cost, then schedule or send. Use when the user says send a WhatsApp blast, message all my customers on WhatsApp, WhatsApp broadcast, or announce on WhatsApp."
metadata:
  version: "1"
  group: "Chatty"
  title: "WhatsApp Broadcast"
  beta: "true"
---

# WhatsApp Broadcast

One message to many people, done the way Meta allows.

If the plan has several workspaces, call `workspaces_list` first and ask which one, then pass `workspace=<id>` to every tool below.

## 1. Rules (tell the user first)

WhatsApp only allows approved templates for messages that start a conversation, Meta bills each delivery (marketing
templates cost the most), and only people who agreed to hear from the business may be messaged. People can reply,
and replies land in the inbox (Chatty can answer).

## 2. The template

`whatsapp_list_templates`: approved ones. None fits: write one with the user and submit it (`whatsapp-templates`),
then wait for approval (up to 24 hours).

## 3. The audience

`contacts_list` filtered by tag. No contacts yet: `contacts_import` (only people who opted in). Segments: `contact-segments`.

## 4. Draft, check, send

`broadcasts_create` with the template (and its variables, e.g. first name). `broadcasts_add_recipients` with contact
ids or the segment. Show the user: the message, how many people, the estimated Meta cost. On an explicit yes,
`broadcasts_send` (now, or `schedule_at`).

## 5. After

`broadcasts_list` for delivered, read and failed counts. Replies: `inbox-zero` or a WhatsApp DM agent.
