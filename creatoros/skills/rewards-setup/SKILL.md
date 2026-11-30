---
name: rewards-setup
description: "Set a Creator OS user up to get paid for clips on Content Rewards, entirely from chat and on their own Claude plan. Use when the user wants to make money clipping, get started with Content Rewards, or put Clippy to work on a campaign. Connects their socials, signs in to Content Rewards (emailed code) and Whop (where payouts land), links the posting accounts, finds and checks a campaign, joins it on their yes, launches a Clippy agent and schedules the recurring pick work. They end with a running campaign agent."
metadata:
  version: "1"
  group: "Content Rewards"
  title: "Rewards Setup"
---

# Rewards Setup

Content Rewards pays per 1,000 views for clips of creators, podcasts and streams. Creator OS does the heavy work
(watching the creators, downloading, transcribing, editing, posting, submitting each post within the campaign's
30 minute window). The user's own Claude can pick the moments, so it runs on their plan. Go step by step, confirm
each step worked before the next, and keep the user's part to opening a link, reading a code or answering a choice.

If the plan has several workspaces, call `workspaces_list` first and ask which one this campaign belongs in (or
create a niche workspace with `workspaces_add`), then pass `workspace=<id>` to every tool below, so the campaign's
pages, agent and brand memory stay together. One Content Rewards and one Whop login cover every workspace. On an
à la carte plan, `workspaces_map` gives each workspace's number: pass it as `set` on the `rewards_*` tools.

## 1. Social accounts

`clipper_list_accounts` (or `list_accounts`) shows what's connected. Clipping pays on TikTok, Instagram, YouTube
and X. If they need one, `get_connect_link` with the `platform` and give them the `auth_url`. New, empty pages are
fine: campaigns pay on views, not followers, unless a campaign says otherwise.

## 2. Content Rewards sign-in

Follow the `connect-rewards` skill's sign-in steps: `rewards_status`; if not signed in, ask for their email (the
one their Whop account uses), `rewards_signin_send_code { email }`, ask for the emailed code, then
`rewards_signin_verify { email, code }`.

## 3. Whop (where the money lands)

Follow the `connect-whop` skill: `rewards_earnings`; if `connected` is false, `rewards_whop_connect`, give them the
`url`, and check `rewards_earnings` again once they say they're done.

## 4. Link the posting accounts on Content Rewards

A campaign only pays posts from linked accounts. `rewards_accounts` lists them with their link state. For each
unlinked one they want to earn on: `rewards_link_account { platform }`, give them the `url` (they sign in to that
network), then confirm with `rewards_accounts`.

## 5. Find a campaign

`rewards_opportunities` (ranked picks per format; narrow with `category` for the niche and `platform`), or
`rewards_campaigns { q, platform, sort }`. Prefer clipping campaigns on networks they have linked, a low view
minimum, budget left and a record of approvals. A network listed at a rate of 0 does not pay: don't post there.
The `find-campaigns` skill has the full ranking.

Then `rewards_campaign_get { campaign_id }` and read `before_you_commit` to the user:
- `blockers` are deal breakers their pages may not meet (link in bio, pre-approval, a dedicated page, follower or
  country rules). If one applies and they can't meet it, pick another campaign.
- `handled` is what the agent applies by itself (required hashtags or caption line, the logo, minimum length).
Also note the source: whose videos the campaign wants clipped (a creator's channel, a podcast, a Drive folder).

## 6. Join and launch Clippy (on their yes)

Show the campaign, its pay terms and the pages that will post, and ask for a yes. Then:
1. `rewards_join { campaign_id }`.
2. `clipper_autopilot_create` with:
   - `reward_campaign_id`: the campaign.
   - `creators`: the channels the brief names, as `[{ url }]` or `[{ network, handle }]`
     (`clipper_search_creators` finds them).
   - `template`: `podcast`, `comedy`, `gaming` or `golf`, whichever matches the source.
   - `account_ids`: the linked pages to post to.
   - `one_page_per_clip: true` when the brief counts the same video on several pages as spam, or when posting to
     more than one page.
   - `brain: "agent"`: the user's own Claude picks the moments (no API key needed). Use `"auto"` instead if they
     saved an AI key in Smarty Keys and want Clippy to pick on it.
   - `caption_tags` only if the brief needs tags the agent didn't already apply.
3. `rewards_agents` shows the agent with its campaign fit (`ok`, `warn` or `blocked` and why).

## 7. Keep it running on their plan

With `brain: "agent"`, each new video waits until their Claude picks the moments. Set up a scheduled task in their
Claude (Claude Code or the Claude app) to run every 2 to 3 hours with this prompt:

> Check Creator OS for clips waiting on me: call clipper_pending. For each run, read the transcript with
> clipper_get_transcript, pick the strongest self-contained moments that fit the campaign brief (hook in
> the first 2 seconds, a clear payoff, the campaign's rules), give each a 0-100 score, and send them with
> clipper_submit_picks. Then call rewards_reviews and tell me if anything got approved or rejected.

Clippy renders, posts at the page's open slots and submits each post to the campaign by itself.

## 8. What to tell them

- What was set up: pages, campaign, agent, schedule.
- How it pays: views past the campaign minimum, then the brand's review (`review_required` = waiting for the brand,
  `approved` = it pays), into Whop.
- Where to watch: the Rewards page in Creator OS. Offer `/review-status`, `/earnings-report` and, weekly,
  `/campaign-optimizer`.
