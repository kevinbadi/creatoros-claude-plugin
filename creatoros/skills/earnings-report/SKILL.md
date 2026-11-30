---
name: earnings-report
description: "Report what a user has earned from Content Rewards and what is about to pay: the Whop balance (available, pending, last 30 days, all time) next to Creator OS's per campaign and per page view of posts over the minimum, estimated earnings, views by day and posts close to paying. Use when the user asks how much they made, what their clipping earned, which campaign or page makes the most, or for a money check-in. They end with the numbers and where to push."
metadata:
  version: "1"
  group: "Content Rewards"
  title: "Earnings Report"
---

# Earnings Report

Two sources: Whop holds the real money Content Rewards paid out; Creator OS estimates what posts are earning before
it lands. Keep them apart and label estimates as estimates. Every number comes from a tool call.

If the plan has several workspaces, call `workspaces_list` first and ask which one, then pass `workspace=<id>` to
every tool below. On an à la carte plan, pass `set: "all"` on `rewards_analytics` to read every workspace at once
(one Whop login covers the whole plan).

## 1. The real money

`rewards_earnings`. If `connected` is false, say so and offer `/connect-whop`; carry on with the estimates. Else
show available, pending, earned in the last 30 days and all time, exactly as returned.

## 2. The estimate

`rewards_analytics` with `days` (default 30; use the user's window if they named one). It returns posts over each
campaign's minimum, estimated earnings, views by day, per campaign and per page, and posts close to paying.

## 3. Work it out

- **By campaign:** estimated earnings, posts over the minimum, views. Which campaign carries it.
- **By page:** same, per page. A page with many posts and none over the minimum is a weak page or a weak fit.
- **Trend:** views by day, rising or falling.
- **Close to paying:** posts near the minimum, with how far each has to go.
- If the estimate and Whop differ a lot, say why it can: payouts wait for brand approval and Whop's schedule.

Pending reviews explain gaps between estimate and paid: `rewards_reviews { status: "review_required" }` counts
what waits for the brand.

## 4. Report

1. One line: e.g. "$X available on Whop, about $Y more estimated from 12 posts over the minimum".
2. Whop balance lines.
3. A table per campaign and per page: posts, over minimum, views, estimated earnings.
4. Posts close to paying.
5. Two or three next moves from the numbers: a page to post more on, a campaign to drop, one to double.

Offer `/campaign-optimizer` to act on it, or `/review-status` for what's waiting.
