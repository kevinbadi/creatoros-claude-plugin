---
name: clippy-pages
description: "Explain and tune how Clippy posts to each page: posts per day, posting hours in the brand's timezone, pausing a page, the queue of clips waiting, how a stronger clip swaps out a weaker booked one, and one page per clip. Use when the user says how often does my clip page post, post more on TikTok, stop posting on this account, why did this clip post and not that one, what's queued, or change my posting hours."
metadata:
  version: "1"
  group: "Clippy"
  title: "Clippy Pages"
---

# Clippy Pages

This is a Creator OS skill. Its full playbook loads from your Creator OS account, so it's always the current version:

1. Call the Creator OS MCP tool `skills_get` with `name: "clippy-pages"`.
2. Follow the playbook it returns, step by step, with the Creator OS tools.

The full skill comes with any Creator OS plan, including the free trial. If `skills_get` answers that it's locked,
tell the user to start a trial at https://www.creatoros.ca/subscribe (or sign in), then try again.
