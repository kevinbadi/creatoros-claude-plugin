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

This is a Creator OS skill. Its full playbook loads from your Creator OS account, so it's always the current version:

1. Call the Creator OS MCP tool `skills_get` with `name: "inbox-report"`.
2. Follow the playbook it returns, step by step, with the Creator OS tools.

The full skill comes with any Creator OS plan, including the free trial. If `skills_get` answers that it's locked,
tell the user to start a trial at https://www.creatoros.ca/subscribe (or sign in), then try again.
