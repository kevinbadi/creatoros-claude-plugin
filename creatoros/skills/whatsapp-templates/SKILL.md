---
name: whatsapp-templates
description: "Write WhatsApp message templates that Meta approves (marketing, utility or authentication), with variables and buttons, submit them for review, and check their status. Use when the user says create a WhatsApp template, my template was rejected, I need a template for a broadcast, or message customers outside the 24 hours."
metadata:
  version: "1"
  group: "Chatty"
  title: "WhatsApp Templates"
  beta: "true"
---

# WhatsApp Templates

Templates that get approved the first time.

If the plan has several workspaces, call `workspaces_list` first and ask which one, then pass `workspace=<id>` to every tool below.

## 1. What it's for

Marketing (offers, news: billed highest), utility (order updates, reminders: about a transaction the person asked
for) or authentication (codes). Picking the wrong category is the top reason for rejection.

## 2. Write it

`smarty_get` for the voice. Rules Meta enforces: no misleading claims, variables `{{1}}` never at the start or end and
never two in a row, a sample value for each, no shortened links, an opt-out line on marketing ("Reply STOP to opt
out"). Buttons: up to 2 call to action (a link, a phone number) or quick replies. Links: the offer's tracked link
(`offers[].trackedUrl`) works.

## 3. Submit

`whatsapp_create_template` with the name (lowercase_with_underscores), language, category and components, or a
`library_template_name` from Meta's pre-approved library (fastest). Review takes up to 24 hours.

## 4. Status

`whatsapp_list_templates`: approved, pending or rejected with the reason. Rejected: fix what the reason says and submit
under a new name. Approved: use it in `whatsapp-broadcast` or `whatsapp_send_template`.
