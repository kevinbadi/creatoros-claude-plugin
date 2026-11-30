---
name: research-niche
description: "Research a niche, a brand or a Content Rewards campaign with a Scrolly study: it searches TikTok for the best-performing shorts, adds a campaign's own approved clips, watches them frame by frame and writes a playbook (moments to clip, footage, formats, edits, hooks, captions, what to avoid). Use when the user says research this niche, study this campaign before I clip it, what works in golf / gaming / podcasts, or find out what wins here. Ends with a playbook Clippy follows."
metadata:
  version: "1"
  group: "Scrolly"
  title: "Research a Niche"
  beta: "true"
---

# Research a Niche

A study is deep research before anyone films or clips: the winners in a niche or campaign, watched closely, turned
into a playbook. Clippy follows the newest playbook for autopilots on that campaign.

If the plan has several workspaces, call `workspaces_list` first and ask which one, then pass `workspace=<id>` to every tool below.

## 1. Pick the subject

- **A Content Rewards campaign:** `rewards_campaigns` to find it (or `rewards_campaign_get` with an id the user
  gave). Its brief and its own top approved clips join the study.
- **A Clippy agent's campaign:** `clipper_autopilot_list`; its campaign is used.
- **A niche or brand:** a plain subject ("golf clip pages", "AI side hustle tutorials").

`scrolly_studies` first: a campaign autopilot already gets a study automatically, and a ready one from the last
three weeks may be enough.

## 2. Pick the goal

- `goal: "editing"` (default): 3 to 5 editing styles and every tool needed to recreate each. Right before clipping.
- `goal: "marketing"`: formats with numbers, hooks, topics, audience, funnels and competitors. Right before
  planning content (then run `/marketing-plan`).

`format`: `short` (default, TikTok), `long` (YouTube long form) or `written` (X and Threads posts).

## 3. Start it

Confirm the subject and goal, then call `scrolly_study_create` with `kind` (`campaign`, `niche` or `brand`), and
`campaign_id`, `autopilot_id` or `subject`. Optional: `queries` (up to 6, the way viewers type them), `notes` (what
to learn), `max_followers` (default any size), `search_days` (default 90), `watch_limit` (2 to 12, default 8),
`teach_smarty` (default true: the niche's audience, words and topics join this workspace's Smarty; set false for
a niche that isn't the user's own brand). Up to 5 a day.

## 4. Follow it

`scrolly_study_get` with `study_id`: status (queued, searching, watching, awaiting_agent, writing, ready, failed)
and what it is doing. If it waits on `awaiting_agent` (no AI key in Smarty Keys), do the watching and the
playbook yourself by following the `scrolly-agent` skill (`skills_get`) (`scrolly_pending`, `scrolly_watch_video`,
`scrolly_submit_analysis`, `scrolly_submit_playbook`). For a campaign, its own winners count most and nothing may
break the brief.

## 5. Report the playbook

From `scrolly_study_get` once ready:

1. The summary in two lines.
2. Moments to clip and footage to download (campaigns).
3. Formats (layout, length, why), the edit, hooks with examples, on-screen text, post captions.
4. Avoid.
5. For an editing study, each style; for a marketing study, audience, topics, funnels and competitors.
6. The evidence: the videos behind it, with views and links.

Offer `/steal-this-edit` to give a style to a Clippy agent, `clipper_autopilot_create` to start clipping the
campaign, or `/marketing-plan` for a marketing study.
