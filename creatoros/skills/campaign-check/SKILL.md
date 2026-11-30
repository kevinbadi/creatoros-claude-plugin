---
name: campaign-check
description: "Read one Content Rewards campaign in full before committing to it: pay per network, view minimum and cap, budget left, the brief's rules, and every blocker the user's pages may not meet. Use when the user asks whether a campaign is worth it, what a campaign requires, if their pages qualify, or before joining any campaign. They end with a clear go or no go and what the agent will handle by itself."
metadata:
  version: "1"
  group: "Content Rewards"
  title: "Campaign Check"
---

# Campaign Check

This is a Creator OS skill. Its full playbook loads from your Creator OS account, so it's always the current version:

1. Call the Creator OS MCP tool `skills_get` with `name: "campaign-check"`.
2. Follow the playbook it returns, step by step, with the Creator OS tools.

The full skill comes with any Creator OS plan, including the free trial. If `skills_get` answers that it's locked,
tell the user to start a trial at https://www.creatoros.ca/subscribe (or sign in), then try again.
