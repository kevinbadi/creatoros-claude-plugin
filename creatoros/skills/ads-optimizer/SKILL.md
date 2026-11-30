---
name: ads-optimizer
description: "Weekly optimization pass on a workspace's paid ads. Use when the user asks to optimize, clean up or improve their ads, cut wasted spend, scale what works, or wants a recurring ads check. Finds losers to pause, winners to scale, tired creatives to refresh and Google search terms to block, proposes every change with its reason, and applies only the ones the user approves."
metadata:
  version: "1"
  group: "Ads"
  title: "Ads Optimizer"
  beta: "true"
---

# Ads Optimizer

This is a Creator OS skill. Its full playbook loads from your Creator OS account, so it's always the current version:

1. Call the Creator OS MCP tool `skills_get` with `name: "ads-optimizer"`.
2. Follow the playbook it returns, step by step, with the Creator OS tools.

The full skill comes with any Creator OS plan, including the free trial. If `skills_get` answers that it's locked,
tell the user to start a trial at https://www.creatoros.ca/subscribe (or sign in), then try again.
