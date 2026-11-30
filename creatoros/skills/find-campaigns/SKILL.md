---
name: find-campaigns
description: "Find the Content Rewards campaigns worth clipping for right now, ranked with plain reasons. Use when the user asks what campaigns pay best, what they should clip for, which campaigns fit their niche or pages, or wants new campaigns to add. Reads the live ranked picks per format, filters to the networks they have linked and their niche, and recommends three with why. They end with a short list ready for /campaign-check."
metadata:
  version: "1"
  group: "Content Rewards"
  title: "Find Campaigns"
---

# Find Campaigns

This is a Creator OS skill. Its full playbook loads from your Creator OS account, so it's always the current version:

1. Call the Creator OS MCP tool `skills_get` with `name: "find-campaigns"`.
2. Follow the playbook it returns, step by step, with the Creator OS tools.

The full skill comes with any Creator OS plan, including the free trial. If `skills_get` answers that it's locked,
tell the user to start a trial at https://www.creatoros.ca/subscribe (or sign in), then try again.
