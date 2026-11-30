---
name: study-winners
description: "Learn what gets approved and paid on a Content Rewards campaign before clipping for it: the brief's references, what the campaign agent already studied from its top approved clips, and a deeper Scrolly study that watches the winners frame by frame and writes a playbook Clippy follows. Use when the user asks what works on a campaign, what clips get approved, how to make better clips for a campaign, or wants to research before joining. They end with the patterns to copy and a playbook in progress."
metadata:
  version: "1"
  group: "Content Rewards"
  title: "Study Winners"
---

# Study Winners

The fastest way to get approved is to copy what the brand already approved. Every pattern you report must come
from a tool's output; say when there isn't enough to go on yet.

If the plan has several workspaces, call `workspaces_list` first and ask which one, then pass `workspace=<id>` to
every tool below. On an à la carte plan, pass the workspace number from `workspaces_map` as `set` on
`rewards_agents`.

## 1. The campaign itself

`rewards_campaign_get { campaign_id }` (find the id with `rewards_campaigns { q }` if they gave a name). Read:
- `approved_posts`, `paid_out_usd` and `health` (`paying`, `new` or `stale`): whether anything wins here at all.
  A `stale` campaign has nothing approved: say so before studying it.
- `references`: the brand's own examples. List them with titles.
- The brief and `requirements`: the rules every winner had to follow (tags, logo, length, footage).

## 2. What the agent already knows

If a Clippy agent works this campaign, `rewards_agents` shows its `winners`: a summary, the shared patterns and how
many of the campaign's top approved clips it studied (refreshed every few days for live agents). Quote the summary
and patterns. No agent yet: this part is empty; go to step 3.

## 3. A deeper study (Scrolly)

Ask before starting one (up to 5 a day). Check `scrolly_studies` first: a campaign agent gets a study of its
campaign automatically, so one may already exist or be ready.

To start one: `scrolly_study_create` with:
- `campaign_id`: the campaign (its brief and top approved clips join the study).
- `kind: "campaign"`, `goal: "editing"` (default: the edit styles and tools) or `"marketing"` (formats, hooks,
  topics, funnels).
- `autopilot_id`: the campaign's Clippy agent, if there is one, so it follows the playbook.
- Optional: `queries` (up to 6 TikTok search phrases), `watch_limit` (2 to 12, default 8), `notes`.

It searches TikTok, adds the campaign's winners, watches them and writes a playbook. Without an AI key the watching
and the playbook wait for you in `scrolly_pending` (follow the `scrolly-agent` skill). Check progress with
`scrolly_study_get { study_id }`; it takes a while, so offer to check back.

## 4. Report

1. Is this campaign paying (approved posts, paid out) and how fresh the data is.
2. The winning patterns: hooks, formats, length, edit, on-screen text, captions. Only patterns two or more winners
   share.
3. The rules they all followed.
4. What to avoid.
5. The study's status and, once ready, its playbook headline.

Offer `/join-campaign` if they haven't joined, or `/clip-for-campaign` to put the patterns to work.
