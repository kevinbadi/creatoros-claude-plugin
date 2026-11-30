---
name: reverse-engineer-report
description: "Write the Reverse engineer marketing report yourself, on your own Claude, from the research the Creator OS server already did. Use when a reverse_engineer run is in status awaiting_agent (reverse_engineer_get shows agent_task): look at the studied winning videos' frame sheets, read their measurements and transcripts, reverse engineer the editing styles into SKILL.md files, map topics, hooks and comment-to-DM funnels, write 15+ video ideas for the business, and submit report.json with reverse_engineer_submit_report."
metadata:
  version: "1"
  group: "Scrolly"
  title: "Research Report"
  beta: "true"
---

# Research Report

This is a Creator OS skill. Its full playbook loads from your Creator OS account, so it's always the current version:

1. Call the Creator OS MCP tool `skills_get` with `name: "reverse-engineer-report"`.
2. Follow the playbook it returns, step by step, with the Creator OS tools.

The full skill comes with any Creator OS plan, including the free trial. If `skills_get` answers that it's locked,
tell the user to start a trial at https://www.creatoros.ca/subscribe (or sign in), then try again.
