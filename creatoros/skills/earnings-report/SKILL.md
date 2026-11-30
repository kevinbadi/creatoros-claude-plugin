---
name: earnings-report
description: "Report what a user has earned from Content Rewards and what is about to pay: the Whop balance (available, pending, last 30 days, all time) next to Creator OS's per campaign and per page view of posts over the minimum, estimated earnings, views by day and posts close to paying. Use when the user asks how much they made, what their clipping earned, which campaign or page makes the most, or for a money check-in. They end with the numbers and where to push."
metadata:
  version: "1"
  group: "Content Rewards"
  title: "Earnings Report"
---

# Earnings Report

This is a Creator OS skill. Its full playbook loads from your Creator OS account, so it's always the current version:

1. Call the Creator OS MCP tool `skills_get` with `name: "earnings-report"`.
2. Follow the playbook it returns, step by step, with the Creator OS tools.

The full skill comes with any Creator OS plan, including the free trial. If `skills_get` answers that it's locked,
tell the user to start a trial at https://www.creatoros.ca/subscribe (or sign in), then try again.
