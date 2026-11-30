---
name: social-analytics
description: "Report how a Creator OS workspace's accounts are growing: followers gained per account, views, reach and engagement over time, the best days and times to post, all compared with the previous period. Use when the user asks how their accounts or socials are growing, how many followers they gained, whether reach is up or down, how this month compares to last, or when to post. Account level, not single posts (that is postanalytics). Ends with a growth table per account and three next moves."
metadata:
  version: "1"
  group: "Statsy"
  title: "Social Analytics"
---

# Social Analytics

This is a Creator OS skill. Its full playbook loads from your Creator OS account, so it's always the current version:

1. Call the Creator OS MCP tool `skills_get` with `name: "social-analytics"`.
2. Follow the playbook it returns, step by step, with the Creator OS tools.

The full skill comes with any Creator OS plan, including the free trial. If `skills_get` answers that it's locked,
tell the user to start a trial at https://www.creatoros.ca/subscribe (or sign in), then try again.
