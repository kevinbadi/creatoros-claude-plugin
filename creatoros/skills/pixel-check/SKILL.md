---
name: pixel-check
description: "Check that ad tracking works: Meta pixel, TikTok pixel, LinkedIn Insight Tag and Google conversion tracking. Use when the user asks if their pixel is set up, why conversions show zero, before launching a conversions or sales campaign, or wants to install tracking on their site. Lists each pixel, whether it fired recently, which events it sees, and gives the install code when it's missing."
metadata:
  version: "1"
  group: "Ads"
  title: "Pixel Check"
  beta: "true"
---

# Pixel Check

This is a Creator OS skill. Its full playbook loads from your Creator OS account, so it's always the current version:

1. Call the Creator OS MCP tool `skills_get` with `name: "pixel-check"`.
2. Follow the playbook it returns, step by step, with the Creator OS tools.

The full skill comes with any Creator OS plan, including the free trial. If `skills_get` answers that it's locked,
tell the user to start a trial at https://www.creatoros.ca/subscribe (or sign in), then try again.
