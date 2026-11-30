---
name: contact-segments
description: "Organise the people the business can message into segments: import contacts who opted in, tag them by interest, stage or source, add custom fields (city, plan, birthday), so broadcasts, sequences and DM flows reach the right people. Use when the user says organise my contacts, tag my customers, segment my list, import contacts, or who should get this message."
metadata:
  version: "1"
  group: "Chatty"
  title: "Contact Segments"
  beta: "true"
---

# Contact Segments

A contact list that's ready for targeted messages.

If the plan has several workspaces, call `workspaces_list` first and ask which one, then pass `workspace=<id>` to every tool below.

## 1. What's there

`contacts_list`: everyone, with tags and subscription status. Count by tag.

## 2. Plan the segments

From `smarty_get` (audiences, offers): 3 to 6 tags that matter, e.g. `lead`, `customer`, `vip`, one per offer interest,
and the source (`ads`, `dm-funnel`, `event`). Custom fields for details messages use: `platform_request` POST
`/v1/custom-fields` `{ name, type }` (text, number, date, select).

## 3. Fill them

- New people: `contacts_import` with tags (only people who agreed to be messaged).
- Existing people: `contacts_import` again with the same phone or id adds the new tags.
- Automatically from now on: a DM flow's `add_tag` step (`dm-flows`), or an automation rule (`automation-rules`).

## 4. Use them

Show the segments with counts and suggest the first message per segment: a broadcast (`whatsapp-broadcast`) or a drip
(`dm-sequences`).
