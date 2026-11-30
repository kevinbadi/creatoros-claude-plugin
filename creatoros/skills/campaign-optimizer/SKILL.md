---
name: campaign-optimizer
description: "A weekly review of every Content Rewards campaign the user works: which agents earn, which get rejected or never pass the view minimum, and what to change. Use when the user asks to optimize their campaigns, a weekly rewards check-in, which campaigns to drop or double down on, or what new campaigns to add. Reads the agents, analytics and reviews, proposes keep, fix, double down, drop and new picks, and applies only the changes they approve. They end with a short plan and the approved changes made."
metadata:
  version: "1"
  group: "Content Rewards"
  title: "Campaign Optimizer"
---

# Campaign Optimizer

This is a Creator OS skill. Its full playbook loads from your Creator OS account, so it's always the current version:

1. Call the Creator OS MCP tool `skills_get` with `name: "campaign-optimizer"`.
2. Follow the playbook it returns, step by step, with the Creator OS tools.

The full skill comes with any Creator OS plan, including the free trial. If `skills_get` answers that it's locked,
tell the user to start a trial at https://www.creatoros.ca/subscribe (or sign in), then try again.
