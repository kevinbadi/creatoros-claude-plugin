---
name: tracked-links
description: "Turn any link into a tracked link that says where it goes (go.creatoros.ca/youtube/yourname, go.creatoros.ca/amazon/...), share one link per place it's posted with a source tag, and report clicks by source, country and device. Use when the user says track my link, make a trackable link, link in bio tracking, how many people clicked, which DM or post drove clicks, or Linktree-style attribution. Covers organic (bio, DMs, comment-to-DM, captions) and ads, and the tracked links Smarty keeps for every offer."
metadata:
  version: "1"
  group: "Statsy"
  title: "Tracked Links"
---

# Tracked Links

One link per destination that counts every click (link-preview bots excluded). The link names the site it goes
to, so people see where they're headed: `go.creatoros.ca/<site>/<name>`, e.g. `go.creatoros.ca/youtube/kevbuildsapps`.
The site comes from the destination itself and the name from its @handle unless the user picks one, so the same
handle on YouTube and Instagram gets two different links.

If the plan has several workspaces, call `workspaces_list` first and ask which one, then pass `workspace=<id>` to every tool below.

## 1. Check what exists

- `links_list`: the workspace's links with clicks and the last 14 days.
- `smarty_get`: every offer with a link already has a tracked one in `offers[].trackedUrl`. Chatty's replies, Posty's
  captions and Clippy send it on their own, tagged `?s=chatty`, `?s=posty` and `?s=clippy`.

Reuse a link that already points to the same destination instead of making another.

## 2. Make a link

`links_create` with `url` (the destination). Optional: `slug`, the ending after the site (permanent, unique per
site), and `title`, a name only the owner sees. Show the user the `short_url`. A link can't be pointed at another
site later; for a new site, make a new link.

## 3. Tag every place it goes

Add `?s=<source>` to the link for each place it's shared, so clicks split by source. Short lowercase tags:

| Where | Tag |
|---|---|
| Instagram bio | `?s=ig-bio` |
| TikTok bio | `?s=tt-bio` |
| YouTube description | `?s=yt-desc` |
| A DM or a comment-to-DM funnel | `?s=dm-<keyword>` |
| A post caption or first comment | `?s=post` |
| An ad | `?s=meta-ads`, `?s=tiktok-ads`... |

Use it in the places that send links: `create_automation` (the DM's link), Chatty's `links` and keyword replies
(`chatty_update`), `create_post` captions and `first_comment`, ad destinations.

## 4. Report

`links_stats` with `link_id` and `days` (7, 30 or 90): clicks per day, top sources (the `?s=` tags), referrers,
countries and devices. Answer the user's question in plain words: which place drove the most clicks, the trend,
and one suggestion (move the link where it works, change the call to action where it doesn't).

## Conversions (sales, sign-ups)

Clicks are counted on every plan. To also see which clicks became sales, the owner adds a tracking site for their
own website or store (`api_request` POST `/v1/tracking-sites`, then the snippet it returns goes on the site) and
makes tracking links on it (`api_request` POST `/v1/tracking-links` with `siteId`, `name` and
`destinations: [{ url, weight }]`). Those work on every plan too and can split traffic between landing pages.
