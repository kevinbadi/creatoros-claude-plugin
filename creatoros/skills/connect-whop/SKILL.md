---
name: connect-whop
description: "Connect Whop, where Content Rewards pays out, to a Creator OS workspace and confirm the balance shows. Use when the user wants to connect Whop, see where their clipping money goes, set up payouts, or when a rewards tool says Whop isn't connected. Gives them a Whop sign-in link, waits for them to finish, then confirms the connection with their available, pending and all-time earnings."
metadata:
  version: "1"
  group: "Content Rewards"
  title: "Connect Whop"
---

# Connect Whop

This is a Creator OS skill. Its full playbook loads from your Creator OS account, so it's always the current version:

1. Call the Creator OS MCP tool `skills_get` with `name: "connect-whop"`.
2. Follow the playbook it returns, step by step, with the Creator OS tools.

The full skill comes with any Creator OS plan, including the free trial. If `skills_get` answers that it's locked,
tell the user to start a trial at https://www.creatoros.ca/subscribe (or sign in), then try again.
