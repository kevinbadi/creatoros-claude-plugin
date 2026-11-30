---
name: rewards-setup
description: "Set a Creator OS user up to get paid for clips on Content Rewards, entirely from chat and on their own Claude plan. Use when the user wants to make money clipping, get started with Content Rewards, or put Clippy to work on a campaign. Connects their socials, signs in to Content Rewards (emailed code) and Whop (where payouts land), links the posting accounts, finds and checks a campaign, joins it on their yes, launches a Clippy agent and schedules the recurring pick work. They end with a running campaign agent."
metadata:
  version: "1"
  group: "Content Rewards"
  title: "Rewards Setup"
---

# Rewards Setup

This is a Creator OS skill. Its full playbook loads from your Creator OS account, so it's always the current version:

1. Call the Creator OS MCP tool `skills_get` with `name: "rewards-setup"`.
2. Follow the playbook it returns, step by step, with the Creator OS tools.

The full skill comes with any Creator OS plan, including the free trial. If `skills_get` answers that it's locked,
tell the user to start a trial at https://www.creatoros.ca/subscribe (or sign in), then try again.
