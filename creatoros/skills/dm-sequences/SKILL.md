---
name: dm-sequences
description: "Set up a drip of DMs: a series of messages sent over days to everyone enrolled (welcome, value, offer, follow-up), on Instagram, Facebook, WhatsApp, TikTok or X, that stops when they reply. Use when the user says DM sequence, drip, nurture sequence, follow up automatically, or send these messages over the next few days. Writes the steps in the brand's voice, enrolls people by hand, from a DM flow or from an automation rule, and reports where everyone is."
metadata:
  version: "1"
  group: "Automations"
  title: "DM Sequences"
  beta: "true"
---

# DM Sequences

A sequence is one account's list of messages, each sent a set time after the one before, to everyone enrolled. By
default a person leaves it when they reply or unsubscribe.

If the plan has several workspaces, call `workspaces_list` first and ask which one, then pass `workspace=<id>` to every tool below.

## 1. Write the steps

`smarty_get` for the voice, the offer and its tracked link (`offers[].trackedUrl` + `?s=sequence`). Draft 3 to 5
messages with the user, e.g. day 0 welcome + the free thing, day 1 a tip, day 3 a result story, day 5 the offer.
Short, one idea each, a question at the end. WhatsApp: messages more than 24 hours after the person's last message
must be approved templates (`whatsapp_list_templates`).

## 2. Save it

`sequences_save` with `account_id`, `platform`, `name` and `steps`:
`[{ order: 1, delayMinutes: 0, message: { text } }, { order: 2, delayMinutes: 1440, message: { text } }, ...]`
(`delayMinutes` counts from the previous step; WhatsApp templates go in `template` instead of `message`). It's a
draft until started. Change it later with `sequences_save` and `sequence_id`.

## 3. Start it and enroll people

1. Explicit yes, then `sequences_set_status` with `status: "active"`.
2. People join three ways:
   - By hand: `contacts_list` to find them, then `sequences_enroll` with `contact_ids`.
   - From a DM flow: an `enroll_sequence` node (`dm-flows`), e.g. everyone who asked for the guide.
   - From a rule: an automation rule's step (`automation-rules`), e.g. every new lead.

## 4. Report

`sequences_list`: every sequence with enrollment stats. `sequences_get` with `enrollments: true`: each person and
the step they're on. Take someone out with `sequences_enroll` and `remove: true`; pause the whole drip with
`sequences_set_status` `paused`; delete with `sequences_delete` on an explicit ask.
