---
name: meta-and-titles
description: "Rewrite blog titles and meta descriptions so more people click them in search results. Use when the user says improve my SEO titles, write meta descriptions, my posts don't get clicks, fix my titles, or check my excerpts. Reviews every article's title, slug and excerpt against its keyword and the competing results, then proposes better ones and saves them only on a yes."
metadata:
  version: "1"
  group: "SEO"
  title: "SEO Titles and Meta"
---

# SEO Titles and Meta

The title and meta description are the ad for the article on the results page. Make each one specific and
worth the click.

If the plan has several workspaces, call `workspaces_list` first and ask which one, then pass `workspace=<id>` to every tool below.

## What can be changed here

- **WordPress:** `title` and `excerpt` through `blog_update_article`. The excerpt is the meta description unless
  an SEO plugin (Yoast, Rank Math) overrides it; those plugin fields can't be set from here, so tell the user
  to check the plugin if their snippet doesn't change.
- **Shopify:** `title` and `excerpt` through `blog_update_article`. The separate SEO title and meta description
  (`seo_title`, `seo_description`) can only be set when the article is created; for an existing article the user
  edits them in Shopify admin (show them the text to paste).
- **Slugs:** don't change them on published articles: links to the old URL break and there's no redirect tool.

## 1. Collect

`blog_list_sites` (pass `account_id` / `blog_id` if several), `blog_list_articles` (`limit` 50, follow `cursor`),
then `blog_get_article` for each one you review: title, excerpt, slug, status, and the first paragraph.
`smarty_get` for the voice and the words the audience uses.

## 2. Check each one

For each article:
- **Keyword:** what it targets (from the body). Is it near the start of the title?
- **Length:** title under about 60 characters, excerpt 150 to 160, so neither gets cut off.
- **Promise:** does the title say what the reader gets (a number, a year, an outcome, "for beginners")?
- **Duplicates:** two articles with near-identical titles compete with each other.
- **Excerpt:** missing, auto-cut from the first lines, or not a reason to click.
- **Competition:** run `seo_serp` on the keyword and read the titles on page 1. Yours should stand
  out (more specific, fresher, a clearer benefit), not copy them.

## 3. Propose

A table: article, current title, new title (with character count), current excerpt, new excerpt (with count),
and one line on why. Leave good ones alone and say so. No clickbait the article doesn't deliver, no em dashes,
no fake years: only put the year in a title if the article really is current for it.

## 4. Confirm and save

Ask which to apply. For each approved one, `blog_update_article` with `article_id` and only `title` and / or
`excerpt` (no `publish`, so status stays). For Shopify, also give the SEO title and description to paste in admin.

## 5. Report

What changed, per article. Click changes take weeks to show and there's no Search Console connection here, so
suggest checking with `/seo-report` in a month.
