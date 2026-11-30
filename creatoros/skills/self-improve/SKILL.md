---
name: self-improve
description: "Self-Improve: audit the whole marketing engine of a workspace (or one workflow, autopilot or content engine in it) against the numbers, the business plan in Smarty and the growth goals, find what's holding growth back, and propose concrete changes, ranked by impact, applied only on the user's go. Use when the user says improve my marketing, what should I change, why am I not growing, audit my setup, self improve, optimize my content engine, check my Clippy / Posty / workflows, or am I on track for my goals."
metadata:
  version: "1"
  group: "Smarty"
  title: "Self-Improve"
---

# Self-Improve

Checks everything the workspace runs (posting, clipping, replies, funnels, workflows, ads, research) against three
things: **the numbers** (analytics), **the plan** (Smarty's brand memory: offers, audiences, pillars, rules) and **the
goals** (followers, views, posts, with deadlines). It ends with a short list of changes ranked by impact, each one a
specific tool call you can approve. Nothing changes without the user's go.

Point it at the whole workspace, or at one engine: "self-improve my Clippy autopilot", "check my comment-to-DM
workflow", "why is Posty underperforming on LinkedIn".

## What you need

A Creator OS connection (MCP) on the workspace to check. Works best with Smarty set up (`smarty-brand-kit`) and
goals set; if either is missing, step 1 says so and helps set it first.

## Steps

1. **Load the plan and the goals.**
   - `smarty_get`: pitch, offers (with links and DM keywords), audiences, pillars, voice, rules, routing.
   - `goals_get`: each goal's target and deadline. No goals? Ask for one (e.g. "+5,000 followers by March 1") and save
     it with `goals_set` (send the full list).
   - Missing brand memory: suggest `smarty-brand-kit` / `smarty_learn` before judging content against it.
2. **Read the numbers** (last 30 days unless the user says otherwise):
   - `analytics_dashboard`, `get_follower_stats`, `get_daily_metrics`: growth per account and per day.
   - `get_post_analytics` / `post_metrics` / `list_posts`: which posts won, which flopped, by format and network.
   - `get_best_time_to_post`, `posting_patterns`: are posts going out when the audience is there, and often enough.
   - `links_stats`: do the offer links get clicks, and from where.
   - Also, when present: `clipper_analytics`, `agent_messages_analytics`, `ads_get_analytics`, `rewards_analytics`.
3. **Map the engine** (what's running and how it's set):
   - Posting: `agent_posts_defaults`, `posting_slots_get`, `agent_posts_list`, `autoblast_list`.
   - Clipping: `clipper_autopilot_list` (bar, pages, learnings), `clipper_pages`.
   - Replies and funnels: `chatty_get`, `list_automations` (comment-to-DM), `dm_flows_list`, `sequences_list`.
   - Workflows and rules: `workflows_list` (+ `workflows_runs` for failures), `automation_rules_list`.
   - Research: `scrolly_studies`, `reverse_engineer_list`.
   If the user named one engine, only map that one (and what feeds it).
4. **Pace against the goals.** For each goal: current value, the rate over the last 30 days, the rate needed to hit
   it by the deadline, and on track / behind / at risk. This is the headline.
5. **Find the gaps.** Check each, with the number that proves it:
   - Content vs plan: are the pillars and offers actually showing up in posts? Are winning formats repeated?
   - Pace: posts per week per network vs what the goal needs; slots outside the best hours.
   - Funnel: posts mention an offer but no comment-to-DM or tracked link; DM links not clicked; Chatty off or
     answering without the offers.
   - Engines: Clippy bar too high (nothing posts) or too low (weak clips post); pages starved or over-booked;
     autopilots whose learnings say "avoid X" while X keeps posting; workflows failing or never triggering.
   - Networks: one network far behind the others for the same content (wrong format, cover, caption or time).
6. **Propose the changes.** At most 7, ranked by expected impact on the goal that's furthest behind. Each one:
   what to change, why (the number), the exact tool call(s) (e.g. `clipper_autopilot_update { virality_threshold: 62 }`,
   `clipper_page_update { posts_per_day: 4 }`, `posting_slots_set`, `smarty_update`, `workflows_update`,
   `create_automation`), and how you'll know it worked.
7. **Apply only what the user approves**, one at a time, confirming each. Then offer to re-run this check in 7 days
   (a scheduled task or a workflow) to compare against today.

## Tell the user

- One line per goal: on track or not, and by how much.
- The ranked changes, each with its number and its one-line fix.
- What you couldn't check (no data yet, engine not set up) and the one thing that would unlock it.

## Common problems

- **Too little data** (new workspace, under ~10 posts): say so; recommend volume and consistency first, not tuning.
- **Goals with no deadline:** pace can't be judged; ask for a date.
- **Several workspaces:** this checks the key's workspace. For another one, connect its key, or use
  `manage-workspaces` to see them all first.
