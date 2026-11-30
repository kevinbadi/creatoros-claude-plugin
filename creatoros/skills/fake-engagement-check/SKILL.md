---
name: fake-engagement-check
description: "Check whether a post's or an account's numbers look real: authenticity scores that flag bought views, likes, comments and followers, with what looks off. Use before paying an influencer or creator, when a post spikes strangely, or when the user asks are these followers real, is this creator legit, or check for fake engagement."
metadata:
  version: "1"
  group: "Statsy"
  title: "Fake Engagement Check"
  beta: "true"
---

# Fake Engagement Check

This is a Creator OS skill. Its full playbook loads from your Creator OS account, so it's always the current version:

1. Call the Creator OS MCP tool `skills_get` with `name: "fake-engagement-check"`.
2. Follow the playbook it returns, step by step, with the Creator OS tools.

The full skill comes with any Creator OS plan, including the free trial. If `skills_get` answers that it's locked,
tell the user to start a trial at https://www.creatoros.ca/subscribe (or sign in), then try again.
