---
name: refresh-article
description: "Update an existing blog article so it ranks again: check it against Google's current top results and real keyword data, fix outdated facts, fill missing sections, add FAQs and internal links, tighten the title and excerpt, in the brand's voice. Use when the user says refresh this post, update my old articles, this post dropped, or improve an existing article. Shows the changes first and saves them only on a yes."
metadata:
  version: "2"
  group: "SEO"
  title: "Refresh an Article"
---

# Refresh an Article

An old article with some authority is often the quickest win: bring it up to what page 1 rewards today.

If the plan has several workspaces, call `workspaces_list` first and ask which one, then pass `workspace=<id>` to every tool below.

## 1. Pick the article

`blog_list_sites` (pass `account_id` / `blog_id` from here on if several). If the user named one, find it in
`blog_list_articles` (`limit` 50, follow `cursor`). If not, list published articles older than 6 months and
suggest candidates: older posts on topics that matter to an offer, and thin ones flagged by `/competitor-gap`.

## 2. Read it

`blog_get_article` with `article_id`: the HTML body, title, excerpt, tags, featured image and status. Work out the
keyword it targets (title, first paragraph, slug).

## 3. Compare with page 1

1. `seo_serp` with the keyword and `domain` = the user's site: Google's top 20 right now and this article's
   `domain_position` (null = not in the top 20). Search Console isn't connected, so there are no clicks or
   impressions to show.
2. One `seo_keyword_volume` call with the main keyword and 3 to 8 variants or questions: volume, difficulty,
   intent and the 12-month trend. If the main keyword has little volume (`found: false`) or a falling trend,
   suggest retargeting to a better variant in the title and headings (keep the slug).
3. Open the top 5 with your own web tools: what do they cover that this article doesn't? Which facts, years,
   prices, tools or screenshots are stale? Which questions searchers ask are unanswered?

(The SEO tools are capped at 300 calls a day per workspace: one call each is enough.)

`smarty_get` for the voice, offers (current links and prices) and FAQs.

## 4. Plan the changes

List them plainly, each with why:
- facts and dates to update (with the source you checked),
- sections to add or merge, paragraphs to cut,
- a new or better FAQ section (`<h2>` then `<h3>` questions),
- intro rewritten to answer the question in the first 2 to 3 sentences,
- 2 to 4 internal links to newer related articles, offer links checked against Smarty,
- title and excerpt (meta description, 150 to 160 characters) if they're weak.

Keep the slug. Changing a published article's slug breaks every link to it, and there's no redirect tool here.

## 5. Show, then save

Show a before / after of the title and excerpt and a summary of the body changes (the changed sections in
full). On a yes, `blog_update_article` with `article_id` and only the fields that changed (`title`, `body_html`,
`excerpt`, `tags`: `tags` replaces the whole list, so send the full list). Don't pass `publish`: the article
keeps its status.

## 6. Report

What changed, the article id and link. Suggest checking its position again in 2 to 4 weeks (`/seo-report`) and
running `/internal-links` so newer posts link back to it.
