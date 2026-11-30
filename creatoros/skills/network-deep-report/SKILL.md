---
name: network-deep-report
description: "A deep report on one network from its own insights: YouTube channel (views, watch time, subscribers, retention), Instagram account (reach, profile visits, story performance), TikTok account, Facebook Page or LinkedIn company page, with what changed and what to do. Use when the user asks for a YouTube report, how is my Instagram really doing, TikTok insights, Facebook Page insights, or LinkedIn page stats."
metadata:
  version: "1"
  group: "Statsy"
  title: "Network Deep Report"
  beta: "true"
---

# Network Deep Report

The numbers each network keeps for itself, explained.

If the plan has several workspaces, call `workspaces_list` first and ask which one, then pass `workspace=<id>` to every tool below.

## 1. The account and window

`list_accounts` for the network. Default the last 28 days vs the 28 before.

## 2. Pull

- `network_insights` with `network` (`youtube`, `instagram`, `tiktok`, `facebook`, `linkedin`), `account_id`,
  `from_date`, `to_date` (`metrics` to pick; the defaults are fine to start).
- Instagram stories: `instagram_stories`, then per story `story_id` for reach, taps and exits.
- YouTube retention for a video: `api_read` `/v1/analytics/youtube/video-retention`.
- Audience: the network's demographics tool (`instagram_demographics`, `youtube_demographics`...).
- Posts: `get_post_analytics` with `platform`.

## 3. Report

Headline numbers vs the previous period, the trend, the top 3 posts and why they won, the audience in one line, and
anything off (a drop in reach, falling retention). Every number from a tool call.

## 4. Three moves

Three changes specific to that network ("first 3 seconds lose 40%: open on the payoff", "stories with a question
sticker get 3x replies").
