---
name: submit-clips
description: "Submit live posts to a joined Content Rewards campaign when they weren't submitted automatically, without tripping the campaign's review queue cap. Use when the user says submit my clips, submit this post to the campaign, a post didn't get submitted, or wants to enter a post they made themselves. Finds live posts not yet submitted, checks the 30 minute window and the review queue, shows the list and submits only on their yes. They end with each post submitted or a clear reason it wasn't."
metadata:
  version: "1"
  group: "Content Rewards"
  title: "Submit Clips"
---

# Submit Clips

This is a Creator OS skill. Its full playbook loads from your Creator OS account, so it's always the current version:

1. Call the Creator OS MCP tool `skills_get` with `name: "submit-clips"`.
2. Follow the playbook it returns, step by step, with the Creator OS tools.

The full skill comes with any Creator OS plan, including the free trial. If `skills_get` answers that it's locked,
tell the user to start a trial at https://www.creatoros.ca/subscribe (or sign in), then try again.
