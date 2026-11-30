---
name: review-status
description: "Show where every submitted Content Rewards post stands with the brand: still tracking under the view minimum, waiting for review, approved (it pays), rejected (with the reason) or removed. Use when the user asks did my clips get approved, why was a clip rejected, what's waiting for review, or for a check-in on submissions. Refreshes the check, groups posts by state and campaign, and turns rejections into fixes. They end knowing what pays and what to change."
metadata:
  version: "1"
  group: "Content Rewards"
  title: "Review Status"
---

# Review Status

After a post is submitted, it pays only once it passes the campaign's view minimum and the brand approves it.
Creator OS checks every submission every 2 hours; this skill reads that and explains it. Report states exactly as
returned.

If the plan has several workspaces, call `workspaces_list` first and ask which one, then pass `workspace=<id>` to
every tool below. On an à la carte plan, pass `set: "all"` to read every workspace at once, or the workspace number
from `workspaces_map` for one.

## 1. Pull the reviews

`rewards_reviews` (newest change first). Pass `refresh: true` to check Content Rewards now (at most every 5
minutes per set). Filter with `status` when the user asks about one state.

States:
- `tracking`: under the campaign's view minimum. Not paying yet.
- `review_required`: past the minimum, waiting for the brand. Counts toward the campaign's review queue cap.
- `approved`: it pays.
- `rejected`: with the reason when the brand gave one.
- `removed`: taken down.

## 2. Add the views

`rewards_posts` gives each clip's views next to the campaign minimum, so you can say how close a `tracking` post is
(e.g. "7,400 of 10,000").

## 3. Read the rejections

Group rejection reasons. Common ones map to fixes:
- Missing tag, caption line or logo: check the campaign agent's `caption_tags` / `design.logo` in `rewards_agents`
  and the brief (`rewards_campaign_get`).
- Off-brief content or wrong source: the agent's goals or creators.
- Duplicate or spam: `one_page_per_clip` on the agent.
Don't change anything here; propose it and offer `/campaign-optimizer` or `clipper_autopilot_update` on their yes.

## 4. Report

1. One line: approved, waiting, tracking, rejected counts.
2. Per campaign: the same counts.
3. Newly approved since they last asked (if they say when).
4. Each rejection with its reason and the fix.
5. If many wait for review, note the queue cap: the agent pauses posting on that campaign when it's full and
   resumes as reviews clear.

Offer `/earnings-report` for the money.
