---
name: clippy-own-agent
description: "Run Clippy with your own agent picking the moments instead of an AI key: read each waiting video's transcript, pick the best moments with a 0-100 score, and send them so Creator OS cuts, captions, renders and posts them. Use when the user says pick my clips, check clips waiting on me, run Clippy without an AI key, clip with my own Claude, or set up a scheduled task to keep picking."
metadata:
  version: "1"
  group: "Clippy"
  title: "Clippy on Your Own Agent"
---

# Clippy on Your Own Agent

This is a Creator OS skill. Its full playbook loads from your Creator OS account, so it's always the current version:

1. Call the Creator OS MCP tool `skills_get` with `name: "clippy-own-agent"`.
2. Follow the playbook it returns, step by step, with the Creator OS tools.

The full skill comes with any Creator OS plan, including the free trial. If `skills_get` answers that it's locked,
tell the user to start a trial at https://www.creatoros.ca/subscribe (or sign in), then try again.
