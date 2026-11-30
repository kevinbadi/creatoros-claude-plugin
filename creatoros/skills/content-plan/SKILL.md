---
name: content-plan
description: "Build a 30-day blog calendar: pillar articles, the supporting articles around each, which offer each one leads to, and the internal links between them. Use when the user asks for a content plan, a blog calendar, an editorial calendar, what should I publish this month, or a 30-day SEO plan. Ends with a dated calendar at the agreed pace and a link map, ready for /write-article and /publish-schedule."
metadata:
  version: "1"
  group: "SEO"
  title: "Content Plan"
---

# Content Plan

Turn keyword clusters into 30 days of articles that link to each other, so each new post lifts the others.

If the plan has several workspaces, call `workspaces_list` first and ask which one, then pass `workspace=<id>` to every tool below.

## 1. Gather the inputs

1. `blog_list_sites` (pick the site; pass `account_id` / `blog_id` if several).
2. `blog_list_articles` (`limit` 50, follow `cursor`): what's published, scheduled and in drafts, with dates.
   Scheduled and draft articles already take slots and topics.
3. `smarty_get`: offers with links, audiences, pillars, topics to avoid.
4. The keyword clusters from `/keyword-research` or the gaps from `/competitor-gap` in this conversation. If
   neither exists, run `/keyword-research` first (or do a short version of it now and say so).
5. The pace from `/seo-setup`. If unknown, ask: articles a week (suggest 2).

## 2. Pick the month's clusters

At 2 a week that's about 8 articles: 1 or 2 clusters. Don't spread thin across many clusters; topical depth
is what makes a small site rank.

For each cluster:
- **Pillar:** one long guide on the pillar keyword (2,000+ words). If an existing article fits, refresh it
  instead (`/refresh-article`) and treat it as the pillar.
- **Supporting:** specific articles (1,000 to 1,500 words), each answering one question fully.

## 3. Order and date

- The pillar goes first (or early) so supporting posts have something to link up to.
- Put the easiest, most offer-relevant supporting posts next.
- Spread posts evenly across the 30 days at the agreed pace, on weekdays, skipping dates already taken by
  scheduled articles.

## 4. Plan the links

For each article list:
- **Links up:** to its pillar (every supporting post).
- **Links across:** to 1 or 2 sibling posts in the same cluster.
- **Links from old posts:** existing articles that should get a link to it once it's live (`/internal-links`).
- **Offer link:** the Smarty offer URL it leads to, and where (mid-article and the end).

## 5. Report

A calendar table: date, title idea, target keyword, pillar or supporting, intent, offer, links up / across.
Then the link map as a short ASCII tree per cluster (pillar at the top, supporting posts below).

Nothing is created yet. Offer next:
- `/write-article` on the first item (drafts only).
- `/publish-schedule` once drafts exist, to book them on these dates.
