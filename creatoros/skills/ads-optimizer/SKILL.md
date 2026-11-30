---
name: ads-optimizer
description: "Weekly optimization pass on a workspace's paid ads. Use when the user asks to optimize, clean up or improve their ads, cut wasted spend, scale what works, or wants a recurring ads check. Finds losers to pause, winners to scale, tired creatives to refresh and Google search terms to block, proposes every change with its reason, and applies only the ones the user approves."
metadata:
  version: "1"
  group: "Ads"
  title: "Ads Optimizer"
  beta: "true"
---

# Ads optimizer

Propose, then apply what the user approves. Never pause, scale or change anything without an explicit yes for that
change in this conversation (or a standing instruction the user wrote, such as a scheduled task prompt that names
the limits).

If the plan has several workspaces, call `workspaces_list` first and ask which one, then pass `workspace=<id>`.

## 1. Read the last 7 days

Follow steps 1 to 3 of the `ads-report` skill: `ads_get_overview`, then `ads_get_analytics` on the campaigns that
spent the most. Skip ads still learning (under 7 days old or under ~50 results).

## 2. Find the changes

- **Pause:** ads that spent 2x the account's average cost per result with no result, or 3x with one.
- **Scale:** ads with cost per result 30%+ under the account's average on steady spend for 5+ days. Raise the
  budget by at most 20% at a time (bigger jumps send most networks back into learning).
- **Cut:** campaigns whose cost per result is 50%+ over target for 7 days: lower the budget, or pause.
- **Refresh:** ads whose CTR fell 3+ days in a row as frequency rose. Suggest a new creative from their best
  recent organic posts (`boost-winners`) or a copy test (`ad-creative-test`); `ads_duplicate` copies an ad paused.
- **Google Search:** `ads_google_search_terms`. Search terms with spend and no conversions that have nothing to do
  with the offer become negative keywords; converting terms that aren't keywords yet become new keywords.
  `ads_google_keywords`: pause keywords with quality score under 4 and spend without conversions.
  `ads_google_recommendations`: mention only the ones that fit the goal.

## 3. Propose

A numbered list, each with the change, the ad or campaign, the numbers behind it and the expected effect, e.g.
"3. Pause 'Spring promo v2': CA$84 spent, 0 leads (account average CA$11 per lead)". Ask which to apply.

## 4. Apply

- Pause / resume: `ads_set_status` with `ad_id`, or `campaign_id` + `platform`.
- Budgets: `ads_update_budget` with `amount` (whole currency units), `type` daily or lifetime, and `ad_id` or
  `campaign_id` + `platform`. A daily budget can't switch to lifetime on OpenAI.
- Google keywords: `ads_request` PATCH `/v1/ads/keywords/{id}` `{"status":"paused"}`; add with POST
  `/v1/ads/keywords` `{ accountId, adSetId, keywords }`.

Report what changed, then suggest running this again in 7 days (or as a weekly scheduled task).
