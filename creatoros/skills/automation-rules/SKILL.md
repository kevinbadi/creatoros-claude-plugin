---
name: automation-rules
description: "Build if-this-then-that rules: when something happens (a post fails, a comment or DM comes in, a lead arrives) do something (email, Slack or Discord alert), on a schedule (check recent posts and boost the ones past 500 likes), or over ads (pause losers, raise budgets on winners). Use when the user says if this then that, alert me when, automatically boost, pause my ads when, automation rule, or kill switch for my ad rules. Previews and backtests before anything runs, tests on a sample, then turns it on after a yes. Also saves and installs templates."
metadata:
  version: "1"
  group: "Automations"
  title: "If This Then That"
  beta: "true"
---

# If This Then That

This is a Creator OS skill. Its full playbook loads from your Creator OS account, so it's always the current version:

1. Call the Creator OS MCP tool `skills_get` with `name: "automation-rules"`.
2. Follow the playbook it returns, step by step, with the Creator OS tools.

The full skill comes with any Creator OS plan, including the free trial. If `skills_get` answers that it's locked,
tell the user to start a trial at https://www.creatoros.ca/subscribe (or sign in), then try again.
