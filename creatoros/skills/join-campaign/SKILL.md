---
name: join-campaign
description: "Join a Content Rewards campaign and put a Clippy agent to work on it: watching the source, clipping, posting to the user's linked pages and submitting each post on its own. Use when the user says join this campaign, start clipping for a campaign, or launch an agent on a campaign. Checks the blockers, shows the plan, joins only on their yes, creates the campaign agent and confirms its campaign fit. They end with an agent working the campaign."
metadata:
  version: "1"
  group: "Content Rewards"
  title: "Join a Campaign"
---

# Join a Campaign

Joining is a commitment on the user's Content Rewards account, and the agent then posts to their pages. Show
exactly what will happen and get an explicit yes in this conversation before `rewards_join` or
`clipper_autopilot_create`.

If the plan has several workspaces, call `workspaces_list` first and ask which one this campaign belongs in, then
pass `workspace=<id>` to every tool below. On an à la carte plan, pass the workspace number from `workspaces_map`
as `set` on the `rewards_*` tools.

## 1. Ready to join?

1. `rewards_status`: signed in to Content Rewards. If not, run `/connect-rewards` first.
2. `rewards_accounts`: which pages are linked. Only linked pages get paid.
3. `rewards_campaign_get { campaign_id }`: read `before_you_commit`. If a blocker applies that they can't meet,
   stop and offer `/find-campaigns`. Campaigns that need an application must be applied to on Content Rewards.

## 2. Plan the agent

Work out with the user, from the brief:
- `creators`: the channels to watch, as `[{ url }]` or `[{ network, handle }]`. `clipper_search_creators
  { network, query }` finds Twitch, Kick or YouTube channels.
- `template`: `podcast`, `comedy`, `gaming` or `golf` (golf is still being tuned), whichever matches the source.
- `account_ids`: linked pages to post to, from `clipper_list_accounts`.
- `one_page_per_clip: true` when the brief counts one video on several pages as spam, or with more than one page.
- `brain`: ask whether they saved an AI key in Smarty Keys. No key (or they want their own Claude to pick):
  `"agent"`, and set up the scheduled pick task from `/rewards-setup` step 7. With a key: `"auto"`.
- Optional: `posts_per_day` (default 3), `virality_threshold` (default 67), `min_s` / `max_s` if the brief sets a
  length, `caption_tags` only for tags not already in `before_you_commit.handled`, `design.logo` only if the brief
  wants a logo and it isn't handled.

## 3. Confirm

Show: the campaign and its pay on their networks, the pages that will post, posts per day, the bar, who picks the
moments, and that each post is submitted to the campaign automatically once live. Ask for a yes.

## 4. Join and launch (after the yes)

1. `rewards_join { campaign_id }`.
2. `clipper_autopilot_create` with `reward_campaign_id` = the campaign and the fields from step 2.
3. `rewards_agents`: find the new agent and read its campaign fit: `ok`, `warn` (with what to fix) or `blocked`
   (no page can be paid; posting is turned off until fixed). Report it truthfully.

## 5. Report

The campaign joined, the agent's name, pages, schedule and fit. Next: `/study-winners` to tune it, or
`/clip-for-campaign` if it runs on `brain: "agent"` and a video is already waiting.
