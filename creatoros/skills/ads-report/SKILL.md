---
name: ads-report
description: "Report how a workspace's paid ads are doing across Meta, Google, TikTok, LinkedIn, X and ChatGPT ads. Use when the user asks how their ads are performing, what they spent, what's working, their ROAS, cost per lead or cost per result, or wants a weekly ads report. Real numbers only, ranked winners and losers, and three next moves."
metadata:
  version: "1"
  group: "Ads"
  title: "Ads Report"
  beta: "true"
---

# Ads report

One clear read on paid ads, from real numbers. Every number comes from a tool call; never estimate one. Money is in
whole units of each ad account's currency: never add two currencies together.

If the plan has several workspaces, call `workspaces_list` first and ask which one, then pass `workspace=<id>`.
A 402 `ads_addon_required` means no Ads add-on: say so and stop.

## 1. Window

Default to the last 7 days, compared with the 7 before. Use the user's window if they named one.

## 2. Pull

1. `ads_list_connections`: the networks connected.
2. `ads_get_overview`: every campaign with its ad sets and ads, with spend, impressions, clicks, CTR, CPC and
   conversions at each level.
3. `ads_get_analytics` for the top campaigns by spend (`campaign_id`) and any ad you single out (`ad_id`): the
   day-by-day series, reach, CPM, conversions and ROAS.
4. Lead campaigns: `ads_list_leads` for the count in the window.

## 3. Work it out

- **Totals per network:** spend, results (conversions, leads or clicks, whichever the campaign is for), cost per
  result, CTR, CPM, ROAS where there's revenue.
- **Change:** each total against the previous window.
- **Winners:** the 3 ads with the lowest cost per result that spent enough to judge (at least 3x the target cost
  per result, or 1,000 impressions when there's no target).
- **Losers:** ads that spent 2x the account's average cost per result with no result, or CTR under half the
  account's average.
- **Fatigue:** ads whose CTR fell for 3+ days in a row while frequency rose.
- **Learning:** ads under 7 days old or with under ~50 results. Say they're still learning; don't judge them.

## 4. Report

1. One line headline (e.g. "CA$412 spent, 38 leads at CA$10.84, down 18% on cost per lead").
2. A table per network: spend, results, cost per result, CTR, ROAS, change.
3. Winners with why (creative, audience, placement), losers with what's wrong.
4. Three next moves. Offer the `ads-optimizer` skill to apply them; never pause or change a budget from this skill.
