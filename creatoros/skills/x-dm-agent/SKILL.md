---
name: x-dm-agent
description: "Set up Chatty to answer X (Twitter) DMs automatically in the brand's voice: replies, links to offers, and keyword funnels (someone DMs APP, they get the link). Use when the user says answer my X DMs, auto reply on Twitter, or set up a DM agent for X. DMs only: X sends no comment events, so replies under posts aren't automated. Checks the account, writes the instructions from Smarty, tests, turns it on after a yes, and shows how to watch it."
metadata:
  version: "2"
  group: "Chatty"
  title: "X DM Agent"
  beta: "true"
---

# X DM Agent

This is a Creator OS skill. Its full playbook loads from your Creator OS account, so it's always the current version:

1. Call the Creator OS MCP tool `skills_get` with `name: "x-dm-agent"`.
2. Follow the playbook it returns, step by step, with the Creator OS tools.

The full skill comes with any Creator OS plan, including the free trial. If `skills_get` answers that it's locked,
tell the user to start a trial at https://www.creatoros.ca/subscribe (or sign in), then try again.
