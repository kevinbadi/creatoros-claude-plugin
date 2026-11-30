---
name: join-campaign
description: "Join a Content Rewards campaign and put a Clippy agent to work on it: watching the source, clipping, posting to the user's linked pages and submitting each post on its own. Use when the user says join this campaign, start clipping for a campaign, or launch an agent on a campaign. Checks the blockers, shows the plan, joins only on their yes, creates the campaign agent and confirms its campaign fit. They end with an agent working the campaign."
metadata:
  version: "1"
  group: "Content Rewards"
  title: "Join a Campaign"
---

# Join a Campaign

This is a Creator OS skill. Its full playbook loads from your Creator OS account, so it's always the current version:

1. Call the Creator OS MCP tool `skills_get` with `name: "join-campaign"`.
2. Follow the playbook it returns, step by step, with the Creator OS tools.

The full skill comes with any Creator OS plan, including the free trial. If `skills_get` answers that it's locked,
tell the user to start a trial at https://www.creatoros.ca/subscribe (or sign in), then try again.
