---
name: keyword-research
description: "Find keywords a blog can realistically rank for and group them into topic clusters. Use when the user asks what should I write about, find keywords, keyword research, what can my blog rank for, or SEO ideas. Uses real Google data from the SEO tools (keyword ideas, monthly volume, difficulty, intent, and what the site already ranks for). Ends with 3 to 6 clusters, each with a pillar keyword, supporting keywords, the reader's intent, real volume and an honest difficulty call."
metadata:
  version: "2"
  group: "SEO"
  title: "Keyword Research"
---

# Keyword Research

Pick keywords this site can win, not the biggest ones. A new or small site ranks for specific questions first.

If the plan has several workspaces, call `workspaces_list` first and ask which one, then pass `workspace=<id>` to every tool below.

## Data rule

Volume, CPC, difficulty (0 to 100) and intent come from Google data through `seo_keyword_ideas`,
`seo_keyword_volume` and `seo_domain_keywords`. Quote them as measured numbers. Only when a keyword comes back
`found: false` (too little data) say "no data, likely very low" instead of a number. The SEO tools are capped at
300 calls a day per workspace (error `daily_limit`): batch, never call per keyword in a loop. Pass `country` if
the site's readers aren't in the US.

## 1. Start from the brand

1. `smarty_get`: offers, audiences (their pains and the words they use), pillars, FAQs, topics to avoid.
2. `blog_list_sites` and `blog_list_articles` (`limit` 50, follow `cursor`): what's already written, so you don't
   suggest a keyword an article already targets.
3. If the user ran `/seo-setup`, use its niche, reader and competitors.

## 2. Pick seeds

Write 5 to 8 seed phrases the way the reader types them: their pains, "how to", "best X for Y", "X vs Y",
"is X worth it", costs, mistakes, templates, and the FAQs from Smarty. Broad enough to grow ideas from.

## 3. Grow and measure

1. `seo_keyword_ideas` once per seed (`limit` 30 to 50). Pool the results and drop duplicates, off-topic phrases
   and anything in Smarty's topics to avoid.
2. Shortlist up to 100 (specific, matching an offer or audience pain), then ONE `seo_keyword_volume` call with
   the whole list for the latest volume, difficulty, intent and 12-month trend. Note rising or seasonal trends.

## 4. Know the site's strength

`seo_domain_keywords` on the user's own domain (`limit` 200):
- **Already ranks:** mark shortlist keywords it holds (position and URL). Positions 4 to 20 are refresh
  candidates (`/refresh-article`), not new articles.
- **Strength:** `total_keywords`, `positions.top_10` and `est_monthly_traffic`. Few or none = a new site:
  target difficulty under about 20. Dozens in the top 10 = up to about 35. Hundreds = 50 and up is fair.
  Also look at the highest difficulty it already ranks top 10 for: that's proven reach.

## 5. Cluster

Group the shortlist into 3 to 6 clusters. Each cluster:
- **Pillar keyword:** the broad one the cluster is about (one long guide), usually the highest volume.
- **Supporting keywords:** 4 to 8 specific ones, each its own article that links up to the pillar.
- **Intent:** informational, commercial, transactional or navigational (from the data). The article must match it.
- **Offer:** which Smarty offer the cluster leads to.
- **Difficulty:** the number, and realistic / stretch / too hard for this site, with the one-line reason.

Drop keywords whose intent is transactional for a product the site doesn't sell, and ones far above the site's
reach unless they're the pillar.

## 6. Report

One line on the site's strength (keywords ranked, top 10 count, estimated monthly traffic). Then a table per
cluster: keyword, intent, volume, difficulty, CPC, trend, already ranks (position or no). Then the 5 keywords to
write first: within the site's reach, decent volume, matching an offer, not ranked yet.

Offer `/competitor-gap` to find more, `/content-plan` to turn the clusters into a calendar, or `/write-article`
on the first keyword.
