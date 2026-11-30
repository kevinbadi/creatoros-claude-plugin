---
name: boost-winners
description: "Find a workspace's best organic posts and boost them as ads on Meta, TikTok (Spark Ads), LinkedIn, Google (YouTube) or X. Use when the user wants to boost a post, put money behind what's already working, or run their first ad the quick way. Ranks the candidates, recommends one with a budget, runs the dry run, and launches only after the user says yes."
metadata:
  version: "1"
  group: "Ads"
  title: "Boost Winners"
  beta: "true"
---

# Boost winners

The fastest good ad is a post that already worked organically: it keeps its likes and comments as social proof.

If the plan has several workspaces, call `workspaces_list` first and ask which one, then pass `workspace=<id>`.

## Money rules

A boost spends real money. Never launch without the user's explicit yes in this conversation to the post, budget,
dates and countries. Always run the dry run first.

## 1. Find the connection

`ads_list_connections`, then `ads_list_ad_accounts` for the network the user wants (ask if several). No connection:
offer the `ads-setup` skill and stop.

## 2. Rank the candidates

`ads_best_posts` with the connection's `account_id`: boostable posts, best first by likes, comments and shares.
Read its notes (accounts that are missing, Instagram not linked). Show the top 5 with platform, date, the first
line, and the engagement. Recommend one: strong engagement relative to that account, posted in the last 60 days,
and still on-message for what they sell.

## 3. Plan the boost

Ask the goal, in plain words, and map it:
- More people seeing it: `engagement` (default) or `video_views` for a video.
- Visits to a page: `traffic` with `link_url` and `call_to_action` (LEARN_MORE, SHOP_NOW, SIGN_UP).
- Leads or sales: point them to the network's campaign builder instead; a boost is the wrong tool.

Suggest a starter budget: a daily budget for 5 to 7 days. Minimums: TikTok $20 a day, LinkedIn $10 a day. Countries:
where their audience is (ask). Budgets are whole units of the ad account currency.

Network specifics:
- **TikTok:** pass the video's post id with `account_id` = its `postingAccountId` from `ads_best_posts`. If the
  video's owner isn't an identity on the advertiser (`ads_tiktok_identities`), ask the creator for a Spark Code
  and send `spark_auth_code` with `account_id` = the TikTok Ads connection. `countries` is required.
- **LinkedIn:** only Company Page posts; `post_id` is the post urn.
- **Meta Instagram posts:** need an Instagram identity on the ad account (`ads_list_instagram_identities`).

## 4. Dry run, confirm, launch

1. `ads_boost_post` with `validate_only: true`. Show every check line. Fix anything that fails and run it again.
2. Show the plan: post, goal, budget per day and total, dates, countries, ad account and currency. Ask for a yes.
3. On yes, call `ads_boost_post` again without `validate_only`.
4. `ads_list_ads` to confirm it exists and show its review status (most networks review ads before they run).

Tell them you can check on it in 3 days with the `ads-report` skill.
