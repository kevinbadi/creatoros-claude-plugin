---
name: account-health
description: "Check every connected social account for problems before they break posting: expired logins, missing permissions, disconnected Pages, Instagram publishing limits, and get the reconnect link for each one that needs it. Use when the user says my post failed, check my accounts, reconnect, is everything connected, or something's wrong with my Instagram."
metadata:
  version: "1"
  group: "Posty"
  title: "Account Health"
  beta: "true"
---

# Account Health

This is a Creator OS skill. Its full playbook loads from your Creator OS account, so it's always the current version:

1. Call the Creator OS MCP tool `skills_get` with `name: "account-health"`.
2. Follow the playbook it returns, step by step, with the Creator OS tools.

The full skill comes with any Creator OS plan, including the free trial. If `skills_get` answers that it's locked,
tell the user to start a trial at https://www.creatoros.ca/subscribe (or sign in), then try again.
