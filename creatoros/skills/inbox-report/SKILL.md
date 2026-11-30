---
name: inbox-report
description: "Report how the DM inbox performs: message volume per day, a day by hour heatmap of when people message, how fast replies go out, which networks and entry points bring conversations, and the busiest accounts. Use when the user asks how is my inbox doing, when do people DM me, how fast do I reply, response time, or DM stats for a client."
metadata:
  version: "1"
  group: "Statsy"
  title: "Inbox Report"
  beta: "true"
---

# Inbox Report

A clear read on the inbox from its real numbers, with three things to change.

If the plan has several workspaces, call `workspaces_list` first and ask which one, then pass `workspace=<id>` to every tool below.

## 1. The window

Default the last 30 days (`from_date` 30 days ago, `to_date` today), or the user's. Note the exact range.

## 2. Pull the numbers

`inbox_report` with each `report`:
- `volume`: messages in and out per day.
- `heatmap`: day x hour of incoming messages.
- `response_time`: how fast replies go out (median and slow tail).
- `sources`: which networks and entry points (ads, comments, stories) start conversations.
- `top_accounts`: the busiest accounts.

Filter with `platform` or `account_id` when the user asks about one.

## 3. Write the report

Short sections: totals and trend, when people message (the top 3 hours as plain times in the user's timezone), how
fast they get answers, where conversations come from, busiest accounts. Every number comes from a tool call.

## 4. Three moves

End with three specific changes, e.g. "Most DMs land 8 to 10pm and wait 6 hours: turn on Chatty for those hours",
"Story replies start 40% of conversations: add a question sticker to every story", "Instagram answers 3x slower than
Facebook". Offer the skill that does each (a DM agent, `inbox-zero`, `messenger-setup`).
