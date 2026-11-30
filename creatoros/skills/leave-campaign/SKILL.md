---
name: leave-campaign
description: "Leave a Content Rewards campaign cleanly: its Clippy agents in this workspace are turned off and their booked posts cancelled, so nothing keeps posting for it. Use when the user says leave this campaign, stop clipping for a campaign, drop a campaign, or a campaign's budget ran out. Shows what will stop and what stays, leaves only on their yes, then confirms. They end with the campaign dropped and nothing posting for it."
metadata:
  version: "1"
  group: "Content Rewards"
  title: "Leave a Campaign"
---

# Leave a Campaign

This is a Creator OS skill. Its full playbook loads from your Creator OS account, so it's always the current version:

1. Call the Creator OS MCP tool `skills_get` with `name: "leave-campaign"`.
2. Follow the playbook it returns, step by step, with the Creator OS tools.

The full skill comes with any Creator OS plan, including the free trial. If `skills_get` answers that it's locked,
tell the user to start a trial at https://www.creatoros.ca/subscribe (or sign in), then try again.
