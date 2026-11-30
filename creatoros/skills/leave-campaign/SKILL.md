---
name: leave-campaign
description: "Leave a Content Rewards campaign cleanly: its Clippy agents in this workspace are turned off and their booked posts cancelled, so nothing keeps posting for it. Use when the user says leave this campaign, stop clipping for a campaign, drop a campaign, or a campaign's budget ran out. Shows what will stop and what stays, leaves only on their yes, then confirms. They end with the campaign dropped and nothing posting for it."
metadata:
  version: "1"
  group: "Content Rewards"
  title: "Leave a Campaign"
---

# Leave a Campaign

Leaving can't be undone from here without joining again, and it cancels scheduled posts. Show exactly what stops
and get an explicit yes in this conversation first.

If the plan has several workspaces, call `workspaces_list` first and ask which one, then pass `workspace=<id>` to
every tool below. On an à la carte plan, pass the workspace number from `workspaces_map` as `set` on the
`rewards_*` tools: leaving affects that workspace's agents only.

## 1. Find the campaign

`rewards_mine` lists the joined campaigns. Match the one they mean and note its `campaign_id`. If they named a
brand with several campaigns, ask which.

## 2. Show what will happen

1. `rewards_agents`: the Clippy agents working this campaign in this workspace, with their pages.
2. `rewards_posts`: this campaign's clips at stage `scheduled` (booked posts that will be cancelled).
3. `rewards_reviews`: submissions still `tracking` or `review_required`.

Tell them:
- **Stops:** these agents are turned off; these booked posts are cancelled.
- **Stays:** posts already live stay up; posts already submitted stay submitted and can still be approved and paid.
  Clips the agents made stay in the library.

If they only want a pause (e.g. the review queue is full), offer `clipper_autopilot_update { autopilot_id,
enabled: false }` instead: it keeps them in the campaign.

## 3. Confirm, then leave

Ask for a yes. On yes: `rewards_leave { campaign_id }`.

## 4. Check

`rewards_mine` no longer lists it, and `rewards_agents` no longer shows its agents as working. Report what was
returned; if something still shows, say so.

## 5. Report

The campaign left, agents turned off, booked posts cancelled, and what stays in review. Offer `/find-campaigns` to
fill the slot.
