---
name: client-report
description: "A weekly report per workspace for agencies and their clients: follower growth, top posts, views, DMs and response time, link clicks and leads, what was done this week and next week's plan, ready to send. Use when the user says client report, weekly report, report for my client, send my client an update, or agency reporting."
metadata:
  version: "1"
  group: "Statsy"
  title: "Weekly Client Report"
  beta: "true"
---

# Weekly Client Report

This is a Creator OS skill. Its full playbook loads from your Creator OS account, so it's always the current version:

1. Call the Creator OS MCP tool `skills_get` with `name: "client-report"`.
2. Follow the playbook it returns, step by step, with the Creator OS tools.

The full skill comes with any Creator OS plan, including the free trial. If `skills_get` answers that it's locked,
tell the user to start a trial at https://www.creatoros.ca/subscribe (or sign in), then try again.
