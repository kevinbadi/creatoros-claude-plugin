---
name: highlevel
description: "Connect a HighLevel (GoHighLevel) sub-account so its CRM works with Creator OS: new contacts, won deals, appointments and paid invoices come in as conversions, ad form leads land in HighLevel as contacts, DM contacts are matched to HighLevel contacts with their messages logged, and a HighLevel tag can become an ad audience. Use when the user says HighLevel, GHL, GoHighLevel, send my leads to my CRM, or sync my CRM. Connects, turns on what the user wants, checks the funnel tag, and backfills past won deals."
metadata:
  version: "1"
  group: "Automations"
  title: "HighLevel CRM"
  beta: "true"
---

# HighLevel CRM

This is a Creator OS skill. Its full playbook loads from your Creator OS account, so it's always the current version:

1. Call the Creator OS MCP tool `skills_get` with `name: "highlevel"`.
2. Follow the playbook it returns, step by step, with the Creator OS tools.

The full skill comes with any Creator OS plan, including the free trial. If `skills_get` answers that it's locked,
tell the user to start a trial at https://www.creatoros.ca/subscribe (or sign in), then try again.
