---
name: ads-setup
description: "Get a Creator OS workspace ready to run ads. Use when the user wants to start running ads, connect an ad account (Meta, Google, TikTok, LinkedIn, X or ChatGPT ads), or asks why their ads tools don't work. Checks the Ads add-on, connects each network, picks the ad account, checks billing and tracking, and ends with what's ready and what's missing."
metadata:
  version: "1"
  group: "Ads"
  title: "Ads Setup"
  beta: "true"
---

# Ads Setup

This is a Creator OS skill. Its full playbook loads from your Creator OS account, so it's always the current version:

1. Call the Creator OS MCP tool `skills_get` with `name: "ads-setup"`.
2. Follow the playbook it returns, step by step, with the Creator OS tools.

The full skill comes with any Creator OS plan, including the free trial. If `skills_get` answers that it's locked,
tell the user to start a trial at https://www.creatoros.ca/subscribe (or sign in), then try again.
