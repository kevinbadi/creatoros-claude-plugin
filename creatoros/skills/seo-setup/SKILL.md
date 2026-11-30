---
name: seo-setup
description: "Connect a blog to Creator OS and set up its SEO plan: the site (WordPress.com, self-hosted WordPress or a Shopify store blog), the niche, who it's for, the offers each article should lead to, and how often to publish. Use when the user says set up my blog, connect WordPress, connect my Shopify blog, start SEO, or I want my agent to write articles. Ends with a one-screen SEO brief the other SEO skills work from."
metadata:
  version: "1"
  group: "SEO"
  title: "SEO Setup"
---

# SEO Setup

Get the blog connected and agree on the few facts every article depends on: niche, reader, offers and pace.

If the plan has several workspaces, call `workspaces_list` first and ask which one, then pass `workspace=<id>` to every tool below.

## 1. Is a blog already connected?

`blog_list_sites`. Each site is an acc_ id with its platform (WordPress or Shopify) and the blogs it holds (a
Shopify store can have several; `blogId` is the default). One site: the other `blog_` tools find it on their own.
Several: ask which one and pass its `account_id` (and `blog_id` for a Shopify store with several blogs) from here on.

## 2. Connect one if not

Ask which kind they have:
- **WordPress.com:** `blog_get_connect_link` with no params. Give the user the `auth_url` to open.
- **Shopify store blog:** ask for the store address, then `blog_get_connect_link` with `shop`
  (e.g. `your-store.myshopify.com`). Give the user the `auth_url`.
- **Self-hosted WordPress (their own domain):** this connects on the Connect page in Creator OS with the site URL,
  a WordPress username and an Application Password (WordPress: Users, Profile, Application Passwords). There is no
  tool for it here: walk them through it and wait.

When they say it's done, call `blog_list_sites` again to confirm the site shows up.

## 3. Read what's there

1. `blog_list_articles` with `limit` 50 (follow `cursor` for more): count published, scheduled and drafts, and
   note the topics already covered and the newest publish date.
2. `smarty_get`: the brand's pitch, offers (with links), audiences (pains, wants, words), voice, pillars, topics
   to avoid, competitors and FAQs. If Smarty is empty or `status` isn't ready, offer the `smarty-brand-kit` skill
   first: articles written without it sound generic.
3. Open the site's homepage and a couple of articles with your own web tools to see the look, depth and tone.

## 4. Agree the plan

Ask only what Smarty and the site didn't answer:
- **Niche:** the one topic area the blog should own (narrow beats broad for a new site).
- **Reader:** who searches for it, and what they want when they land.
- **Offers:** which offer (from Smarty's offers) each kind of article should point to, with its URL.
- **Competitors:** 3 to 5 sites that rank for what they want (Smarty's competitors are a start).
- **Pace:** articles a week. Suggest 2 a week for a solo owner; consistency beats bursts.
- **Review:** do they want to approve every draft (default) or let scheduled drafts publish on their dates?

## 5. Save what belongs to the brand

If the answers added an offer, an audience or a competitor Smarty didn't have, show the change and, on a yes,
`smarty_get`, edit the brain and send the WHOLE brain back with `smarty_update` (fields left out are emptied).
There is no separate SEO settings store: the pace and review choice live in the brief below.

## 6. Report

A short SEO brief they can keep and paste back later:

- Site (platform, URL, `account_id`, `blog_id` if Shopify), articles so far (published / scheduled / drafts).
- Niche, reader, offers with URLs, competitors.
- Pace and review rule.
- Next: offer `/keyword-research`, then `/content-plan`.
