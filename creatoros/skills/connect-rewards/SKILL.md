---
name: connect-rewards
description: "Sign a Creator OS workspace in to Content Rewards and link its posting accounts there. Use when the user wants to connect Content Rewards, sign in to Content Rewards, link their TikTok, Instagram, YouTube or X for campaigns, or when a rewards tool says they aren't signed in. Sends the emailed sign-in code, verifies it, then links each posting account they want to earn on. They end signed in with their pages linked."
metadata:
  version: "1"
  group: "Content Rewards"
  title: "Connect Content Rewards"
---

# Connect Content Rewards

This is a Creator OS skill. Its full playbook loads from your Creator OS account, so it's always the current version:

1. Call the Creator OS MCP tool `skills_get` with `name: "connect-rewards"`.
2. Follow the playbook it returns, step by step, with the Creator OS tools.

The full skill comes with any Creator OS plan, including the free trial. If `skills_get` answers that it's locked,
tell the user to start a trial at https://www.creatoros.ca/subscribe (or sign in), then try again.
