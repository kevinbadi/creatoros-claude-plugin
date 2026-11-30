---
name: publish-schedule
description: "Book the blog's drafts onto publish dates at the agreed pace, so articles go out on their own. Use when the user says schedule my blog posts, publish my drafts, set up a posting schedule for the blog, or space these articles out. Lists drafts and what's already scheduled, proposes dates, and schedules each one on the site only after the user says yes."
metadata:
  version: "1"
  group: "SEO"
  title: "Publish Schedule"
---

# Publish Schedule

A steady pace beats bursts. Put the drafts on dates and let the site publish them.

If the plan has several workspaces, call `workspaces_list` first and ask which one, then pass `workspace=<id>` to every tool below.

## Publishing rule

Scheduling or publishing puts an article live on the user's site. Never call a tool with `publish` or
`publish_date` without the user's explicit yes in this conversation to the exact articles and dates.

## 1. What's waiting

1. `blog_list_sites` (pass `account_id` / `blog_id` from here on if several).
2. `blog_list_articles` (`limit` 50, follow `cursor`): split into drafts, scheduled (with their dates) and
   published (newest date = when the last one went out).
3. For each draft, `blog_get_article`: check it's finished (has a body, a title, an excerpt, no placeholder text
   like "TODO" or "[insert"). Leave unfinished drafts out and say why.

## 2. The pace and the order

- Pace: from `/seo-setup` or `/content-plan` in this conversation, else ask (suggest 2 a week).
- Time: ask the user's timezone and a time of day (default 9:00 local, weekdays).
- Order: follow `/content-plan` if there is one (pillar before its supporting posts). Otherwise the draft most
  tied to an offer first, then oldest draft first.
- Never two articles on one day, and skip dates already taken by scheduled articles.

## 3. Propose

A table: date and time (with timezone), title, keyword, status now. Ask for a yes, or for changes.

## 4. Schedule

On a yes, for each article: `blog_update_article` with `article_id` and `publish_date` (ISO 8601 with the
timezone offset, e.g. `2026-12-02T09:00:00-05:00`, always in the future). Don't send `publish` with it.

For a brand-new article written in this same conversation you can instead pass `publish_date` straight to
`blog_create_article`.

If the user wants one live right now: `blog_update_article` with `publish: true` (after a yes for that article).

## 5. Check it took

`blog_list_articles` again: each booked article should now show as scheduled with its date. If one still reads
as a draft, tell the user plainly and offer to publish it on the day instead (WordPress and Shopify handle a
future date differently, and the site has the last word).

## 6. Report

The schedule as it now stands on the site: date, title, status. To pull one back: `blog_update_article` with
`publish: false` returns it to draft. Offer `/internal-links` after each one goes live, and `/seo-report` weekly.
