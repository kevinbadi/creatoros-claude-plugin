---
name: campaign-check
description: "Read one Content Rewards campaign in full before committing to it: pay per network, view minimum and cap, budget left, the brief's rules, and every blocker the user's pages may not meet. Use when the user asks whether a campaign is worth it, what a campaign requires, if their pages qualify, or before joining any campaign. They end with a clear go or no go and what the agent will handle by itself."
metadata:
  version: "1"
  group: "Content Rewards"
  title: "Campaign Check"
---

# Campaign Check

A campaign that looks good on pay can still never pay this user: a required link in bio, pre-approval, a dedicated
page, or a follower or country rule. Read everything before they join. Nothing here changes anything.

If the plan has several workspaces, call `workspaces_list` first and ask which one, then pass `workspace=<id>` to
every tool below. On an à la carte plan, pass the workspace number from `workspaces_map` as `set` on
`rewards_accounts`.

## 1. Get the campaign

If they gave a name rather than an id, find it with `rewards_campaigns { q }`. Then
`rewards_campaign_get { campaign_id }`.

## 2. Read the money

From the response, per network: rate per 1K views, the view minimum before a post pays, the cap per post, and the
budget left. Work out the minimum's worth in plain words (e.g. "a post pays once it passes 10K views, then $1.50
per 1K up to $X"). A network listed at a rate of 0 does not pay. Note how many approvals and payouts it has.

## 3. Read the rules

- `before_you_commit.blockers`: deal breakers. For each, say whether their pages likely meet it. Check pages with
  `rewards_accounts` (linked or not) and `list_accounts` (followers where shown). Never assume a page meets a
  follower or country rule you can't see: ask.
- `before_you_commit.handled`: what the Clippy agent applies by itself (required hashtags, a required caption line,
  the logo watermark, the minimum length).
- `requirements`: the full checklist (account rules, watermark, caption tags, length, platforms, pre-approval,
  provided footage only, forbidden content).
- The brief: guidelines, creator do's, references. Note the source to clip (a creator's channel, a podcast, a
  Drive folder of footage) and whether one video on several pages counts as spam.

## 4. What this workspace already did

The response also shows what this workspace has done on the campaign (joined, submissions). Mention it if any.

## 5. Verdict

1. One line: go, go with changes, or skip.
2. Pay summary per network they can post on.
3. Blockers: each one, met or not.
4. Handled automatically: the list.
5. What they'd need to do themselves (e.g. add a link in bio, apply on Content Rewards first).

On a go, offer `/study-winners` to see what gets approved, then `/join-campaign`. On a skip, offer
`/find-campaigns`.
