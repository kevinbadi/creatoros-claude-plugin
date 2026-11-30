---
name: find-campaigns
description: "Find the Content Rewards campaigns worth clipping for right now, ranked with plain reasons. Use when the user asks what campaigns pay best, what they should clip for, which campaigns fit their niche or pages, or wants new campaigns to add. Reads the live ranked picks per format, filters to the networks they have linked and their niche, and recommends three with why. They end with a short list ready for /campaign-check."
metadata:
  version: "1"
  group: "Content Rewards"
  title: "Find Campaigns"
---

# Find Campaigns

Pick campaigns the user can actually get paid on: networks they have linked, a view minimum their pages can reach,
budget left and a brand that approves and pays. Every number comes from the tools; never estimate pay.

If the plan has several workspaces, call `workspaces_list` first and ask which one, then pass `workspace=<id>` to
every tool below. On an à la carte plan, pass the workspace number from `workspaces_map` as `set` on
`rewards_accounts` and `rewards_mine`.

## 1. What they can post on

1. `rewards_accounts`: the networks linked on Content Rewards. A campaign only pays posts from linked accounts.
   None linked: offer `/connect-rewards` first (you can still browse).
2. `rewards_mine`: campaigns already joined, so you don't suggest them again.
3. Ask the niche if it isn't obvious from the workspace (gaming, podcasts, sports, comedy, finance, music...) and
   whether they clip only or would also film UGC.

## 2. Pull the ranked picks

`rewards_opportunities` with:
- `category`: their niche, taken from the `categories` list it returns (call once without it if unsure).
- `platform`: one network if they post on just one (`tiktok`, `instagram`, `youtube` or `x`).
- `per`: 6 by default, up to 12 for a wider look.

Picks come grouped by format (clipping, logo on clips, UGC on camera, faceless UGC, slideshows, reposting, sounds,
YouTube long form), each with its reasons. Default to the clipping and logo formats: those are what Clippy does
end to end. For a brand or creator by name, use `rewards_campaigns { q }` (also `platform`, `type`, `min_rate`,
`sort`: opportunity, rate, budget or new).

## 3. Rank for this user

Keep campaigns that:
- Pay on a network they have linked (a network listed at a rate of 0 does not pay there).
- Have a view minimum their pages can realistically reach. A fresh page: favour low minimums.
- Have budget left per creator and a record of approvals and payouts.
- Have a source Clippy can watch (a Twitch, Kick or YouTube channel, a podcast) for clipping campaigns.

Drop anything already joined. For the top 3, call `rewards_campaign_get { campaign_id }` to see the pay per
network, the minimum and cap per post, and `before_you_commit`, so you don't recommend one with a blocker they
can't meet (link in bio, pre-approval, a dedicated page, follower or country rules).

## 4. Report

A short table: campaign, format, pay per 1K on their networks, view minimum, budget left, and one line of why
(from the tool's reasons). Then your top pick and why it fits their pages. Mention any blocker on the runners up.

Offer `/campaign-check` for a deeper read of one, `/study-winners` to see what gets approved, or `/join-campaign`
when they're ready.
