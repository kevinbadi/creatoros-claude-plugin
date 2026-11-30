---
name: tiktok-dm-agent
description: "Set up Chatty to answer TikTok DMs automatically in the brand's voice: replies, links to offers, and keyword funnels (a comment reply says DM me APP, the person DMs APP, they get the link). Use when the user says answer my TikTok DMs, auto reply on TikTok, or set up a TikTok DM agent. Checks the account and its region, writes the instructions from Smarty, tests real-looking DMs, turns it on after a yes, and shows how to watch it."
metadata:
  version: "2"
  group: "Chatty"
  title: "TikTok DM Agent"
  beta: "true"
---

# TikTok DM Agent

This is a Creator OS skill. Its full playbook loads from your Creator OS account, so it's always the current version:

1. Call the Creator OS MCP tool `skills_get` with `name: "tiktok-dm-agent"`.
2. Follow the playbook it returns, step by step, with the Creator OS tools.

The full skill comes with any Creator OS plan, including the free trial. If `skills_get` answers that it's locked,
tell the user to start a trial at https://www.creatoros.ca/subscribe (or sign in), then try again.
