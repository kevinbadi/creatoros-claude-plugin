---
name: clip-for-campaign
description: "Work a Content Rewards campaign's Clippy agent: pick the moments for videos waiting on you (agent-brain runs), check the clips it made, their virality scores and post status, and fix weak ones. Use when the user says pick my clips, check clips waiting on me, how are my campaign clips, or when the scheduled pick task runs. Reads each waiting transcript, picks the strongest moments that fit the brief, sends them with scores, then reviews the finished clips. They end with clips rendering and a read on quality."
metadata:
  version: "1"
  group: "Content Rewards"
  title: "Clip for a Campaign"
---

# Clip for a Campaign

This is a Creator OS skill. Its full playbook loads from your Creator OS account, so it's always the current version:

1. Call the Creator OS MCP tool `skills_get` with `name: "clip-for-campaign"`.
2. Follow the playbook it returns, step by step, with the Creator OS tools.

The full skill comes with any Creator OS plan, including the free trial. If `skills_get` answers that it's locked,
tell the user to start a trial at https://www.creatoros.ca/subscribe (or sign in), then try again.
