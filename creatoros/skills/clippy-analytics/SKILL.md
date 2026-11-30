---
name: clippy-analytics
description: "Report how Clippy's posted clips are doing: views and engagement per clip, per page, per network and per autopilot, the best and worst performers with links to the live posts, and what to change next. Use when the user says how are my clips doing, Clippy stats, which clips went viral, best clips this week, or which page is working."
metadata:
  version: "1"
  group: "Clippy"
  title: "Clippy Analytics"
---

# Clippy Analytics

This is a Creator OS skill. Its full playbook loads from your Creator OS account, so it's always the current version:

1. Call the Creator OS MCP tool `skills_get` with `name: "clippy-analytics"`.
2. Follow the playbook it returns, step by step, with the Creator OS tools.

The full skill comes with any Creator OS plan, including the free trial. If `skills_get` answers that it's locked,
tell the user to start a trial at https://www.creatoros.ca/subscribe (or sign in), then try again.
