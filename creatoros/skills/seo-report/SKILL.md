---
name: seo-report
description: "A weekly SEO check-in for the blog: what was published, what's scheduled, the site's Google rankings (keywords ranked, positions, movers, estimated traffic), live position checks for the target keywords, and the three things to fix or write next. Use when the user asks how is my blog doing, SEO report, am I ranking, weekly blog update, or what should I do next for SEO. Uses real Google data from the SEO tools; Search Console (real clicks and impressions) isn't connected yet."
metadata:
  version: "2"
  group: "SEO"
  title: "SEO Report"
---

# SEO Report

A short weekly read on the blog: what shipped, where it ranks on Google, and what to do next.

If the plan has several workspaces, call `workspaces_list` first and ask which one, then pass `workspace=<id>` to every tool below.

## Data rule

Rankings come from Google data: `seo_domain_keywords` (what the site ranks for, refreshed by the provider, not
by the minute) and `seo_serp` (Google's top 20 right now). Positions are real; traffic is an estimate from
position and volume, so say "estimated visits". Search Console isn't connected yet, so there are no real clicks
or impressions: say this once at the top and never invent them. The SEO tools are capped at 300 calls a day per
workspace (error `daily_limit`). Pass `country` if the readers aren't in the US.

## 1. What shipped

1. `blog_list_sites` (pass `account_id` / `blog_id` from here on if several).
2. `blog_list_articles` (`limit` 50, follow `cursor`): articles published in the last 7 days (and 30 days),
   what's scheduled for the next 7, drafts waiting for review.
3. Compare with the pace from `/seo-setup` or `/content-plan` if it's in this conversation: on pace, ahead or
   behind.

## 2. Rankings

`seo_domain_keywords` on the site's domain (`limit` 200, or the blog's path if the blog is a section of a
bigger site):
- **Totals:** `total_keywords`, `positions` (top 3 / 10 / 20), `est_monthly_traffic`.
- **Movers:** keywords with `change` new or up (wins), down (watch).
- **Top pages:** group keywords by `url` to see which articles carry the site.

If the user gave last week's report, compare the totals too. Otherwise say this is the baseline.

## 3. Spot-check target keywords

For up to 10 target keywords that `seo_domain_keywords` didn't return (articles published more than 3 weeks
ago, newest pillars first, keyword from the title, first paragraph or slug): `seo_serp` with `keyword` and
`domain` set to the site. Record `domain_position` (null = not in the top 20) and who holds #1 and what kind of
page it is.

## 4. Find what to fix

- **Close calls:** positions 8 to 20: a refresh (`/refresh-article`) or more internal links (`/internal-links`)
  can push these onto page 1. Highest volume first.
- **Dropping:** `change` down on a keyword that matters to an offer.
- **Not ranking after 2+ months:** the keyword may be too hard (compare its difficulty with what the site ranks
  for); consider a narrower angle.
- **Weak snippets:** titles over 60 characters, empty or cut excerpts (`/meta-and-titles`).
- **Gaps:** keywords in the plan still unwritten.

## 5. Report

1. One line on the data: Google rankings are real, traffic is estimated, Search Console isn't connected.
2. Shipped: published this week, scheduled next week, drafts waiting, pace.
3. Totals: keywords ranked, top 3 / 10 / 20, estimated monthly traffic, change since last report.
4. A table: article, keyword, volume, position, change, who's #1.
5. Three next moves, each a skill to run on a named article or keyword.
