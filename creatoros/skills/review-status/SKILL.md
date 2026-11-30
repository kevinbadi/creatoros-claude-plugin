---
name: review-status
description: "Show where every submitted Content Rewards post stands with the brand: still tracking under the view minimum, waiting for review, approved (it pays), rejected (with the reason) or removed. Use when the user asks did my clips get approved, why was a clip rejected, what's waiting for review, or for a check-in on submissions. Refreshes the check, groups posts by state and campaign, and turns rejections into fixes. They end knowing what pays and what to change."
metadata:
  version: "1"
  group: "Content Rewards"
  title: "Review Status"
---

# Review Status

This is a Creator OS skill. Its full playbook loads from your Creator OS account, so it's always the current version:

1. Call the Creator OS MCP tool `skills_get` with `name: "review-status"`.
2. Follow the playbook it returns, step by step, with the Creator OS tools.

The full skill comes with any Creator OS plan, including the free trial. If `skills_get` answers that it's locked,
tell the user to start a trial at https://www.creatoros.ca/subscribe (or sign in), then try again.
