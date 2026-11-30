---
name: write-article
description: "Study Google's current top results and the real search volume for one keyword, then write a better blog article in the brand's voice: outline, sections, FAQs, schema-ready structure, internal links and the offer, saved as a draft on the user's WordPress site or Shopify blog. Use when the user says write a blog post, write an article about X, draft an SEO article, or write the next post in my plan. Ends with a draft for the user to review; nothing is published without a yes."
metadata:
  version: "2"
  group: "SEO"
  title: "Write an Article"
---

# Write an Article

Write the best page on the internet for one keyword, in the brand's voice, and save it as a draft.

If the plan has several workspaces, call `workspaces_list` first and ask which one, then pass `workspace=<id>` to every tool below.

## 1. The keyword and the site

Confirm one target keyword (from `/content-plan`, `/keyword-research` or the user). Then:
1. `blog_list_sites`: the site (pass `account_id` and, for a Shopify store with several blogs, `blog_id`).
2. `blog_list_articles` (`limit` 50, follow `cursor`): make sure no article already targets this keyword (if one
   does, offer `/refresh-article` instead) and note 3 to 5 related articles to link to.
3. `smarty_get`: voice (tone, words to use and avoid, examples), audiences (pains, objections, their words),
   offers with URLs, FAQs, rules, topics to avoid.

## 2. Research page 1

1. `seo_serp` with the keyword (and `domain` = the user's site, to see if it already shows): Google's top 20
   right now with titles, URLs and snippets.
2. One `seo_keyword_volume` call with the main keyword and 3 to 8 secondary ones (variants, "People also ask"
   style questions): keep the secondaries with real volume and matching intent for headings and FAQs. If the
   main keyword is `found: false` or far harder than the site can rank for, say so and suggest a narrower one.
   (The SEO tools are capped at 300 calls a day per workspace: one call each is enough.)

Then open the top 5 to 8 results with your own web tools and note:
- the format that wins (guide, list, comparison, how-to) and roughly how long they are,
- what every top page covers (must-haves),
- what they miss or get wrong (your edge: steps, examples, numbers with sources, first-hand experience),
- questions searchers ask (your FAQs), using the measured secondary keywords first.

## 3. Outline, then check in

Show the keyword data (volume, difficulty, intent) and the outline: title (keyword near the start, under 60 characters), slug, H2s / H3s, the FAQ questions,
where internal links and the offer go. Ask for changes before writing the full piece if the user wants to steer.

## 4. Write

- HTML only: `<h2>` / `<h3>`, `<p>`, `<ul>` / `<ol>`, `<a>`, `<table>` where it helps. No `<h1>` (the title is it).
- Keyword in the title, the first paragraph, one heading and the slug. Write for the reader, not the keyword.
- Answer the question in the first 2 to 3 sentences, then go deep.
- When something is a flow or structure, add an ASCII diagram right after the intro as
  `<figure class="diagram"><pre><code>...</code></pre><figcaption>...</figcaption></figure>` (escape `<`, `>`, `&`;
  lines under 72 characters).
- An FAQ section: `<h2>` "Frequently asked questions", each question an `<h3>` with a short `<p>` answer
  (schema-ready: the user's SEO plugin or theme can mark it up as FAQPage).
- 3 to 5 internal links to the related articles, and the Smarty offer link where it truly helps.
- Brand voice from Smarty. Never invent stats, quotes or prices: cite a source you opened, or leave it out.

## 5. Save as a draft

`blog_create_article` with `title`, `body_html`, `slug`, `excerpt` (150 to 160 characters, the meta
description), `tags`, and `image_url` + `image_alt` if the user gave an image. Shopify: also `seo_title` and
`seo_description`. Leave `publish` and `publish_date` out, so it saves as a draft.

## 6. Report

The title, slug, word count, the excerpt, the outline, the links used and the article id. Ask them to review it.
Publishing now (`blog_update_article` with `publish: true`) or scheduling it needs their explicit yes; offer
`/publish-schedule` and `/internal-links` (to point older posts at it once it's live).
