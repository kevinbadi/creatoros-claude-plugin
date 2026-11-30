---
name: campaign-optimizer
description: "A weekly review of every Content Rewards campaign the user works: which agents earn, which get rejected or never pass the view minimum, and what to change. Use when the user asks to optimize their campaigns, a weekly rewards check-in, which campaigns to drop or double down on, or what new campaigns to add. Reads the agents, analytics and reviews, proposes keep, fix, double down, drop and new picks, and applies only the changes they approve. They end with a short plan and the approved changes made."
metadata:
  version: "1"
  group: "Content Rewards"
  title: "Campaign Optimizer"
---

# Campaign Optimizer

Run weekly. Judge each campaign on money and approval, not on clip count. Propose, then act only on what the user
approves in this conversation.

If the plan has several workspaces, call `workspaces_list` first, then pass `workspace=<id>` to every tool below
(or review each). On an à la carte plan, pass `set: "all"` on the `rewards_*` tools that take it to see the whole
plan at once.

## 1. Pull the week

1. `rewards_agents`: each campaign agent with its campaign, pay, campaign fit (`ok`, `warn`, `blocked`), goals,
   what it learned, the winners it studied and its last 30 days.
2. `rewards_analytics { days: 7 }` (and `days: 30` for the trend): posts over the minimum, estimated earnings,
   per campaign and per page.
3. `rewards_reviews`: approved, waiting, rejected with reasons, per campaign.
4. `rewards_posts`: clips stuck at `held` (scored under the bar) or `failed`.
5. `rewards_earnings`: the Whop balance, for context.

## 2. Judge each campaign

- **Double down:** posts pass the minimum and get approved. Options: more `posts_per_day`, more pages
  (`account_ids`), more creators to watch.
- **Fix:** views but rejections (fix the cause: tags, logo, brief fit, duplicates with `one_page_per_clip`), or
  approved but few pass the minimum (better hooks: offer `/study-winners`; a lower or higher
  `virality_threshold`).
- **Drop:** nothing over the minimum after two weeks of posting, a `blocked` fit, the campaign's budget nearly gone
  (`rewards_campaign_get`), or mostly rejected with no clear fix.
- **New:** if a slot frees up or the user wants more, `rewards_opportunities` for their niche and linked networks.

Only claim a cause the data shows (a rejection reason, a numbers gap). Say when a campaign is too new to judge.

## 3. Propose

A table: campaign, 7-day estimated earnings, posts over minimum, approved / rejected, verdict, the exact change.
Then up to 3 new campaigns with reasons. Ask which changes to make.

## 4. Apply (only what they approved)

- Agent changes: `clipper_autopilot_update { autopilot_id, ... }` (`posts_per_day`, `account_ids`, `creators`,
  `virality_threshold`, `caption_tags`, `design`, `one_page_per_clip`, `enabled` to pause).
- Drop a campaign: the `/leave-campaign` steps (`rewards_leave` turns off its agents and cancels booked posts).
- New campaign: `/campaign-check`, then `/join-campaign`.

## 5. Report

What changed, what you'll watch next week, and the one number to beat.
