---
name: spy-competitor-ads
description: "See what ads competitors are running right now in the public Meta and LinkedIn Ad Libraries: their offers, hooks, formats, landing pages and how long each ad has been running (long runners are the winners), then turn it into ad angles for the user. Use when the user says spy on competitor ads, what ads is X running, ad library, competitor ad research, or find ad ideas."
metadata:
  version: "1"
  group: "Scrolly"
  title: "Spy on Competitor Ads"
  beta: "true"
---

# Spy on Competitor Ads

Competitors' live ads, read like a strategist, turned into angles to test. Every plan; no ad account needed.

If the plan has several workspaces, call `workspaces_list` first and ask which one, then pass `workspace=<id>` to every tool below.

## 1. Who to look at

The competitors from the user, else `smarty_get` (`competitors`). For each, the advertiser name or their Facebook
Page id, and the countries they sell in.

## 2. Pull their ads

`ads_library_search` with `advertiser` (or `page_ids`), `countries`, `status: "ACTIVE"`; `q` for keyword searches across
everyone ("protein powder"). LinkedIn: `platform: "linkedin"` with a connected LinkedIn `account_id`. Meta shows every
active ad in the EU and political ads worldwide; outside the EU results can be thin, so try an EU country too.

## 3. Read them

For each competitor: how many ads are live, which have run longest (a long runner pays for itself), the offers and
prices, hooks (first line, first frame), formats (video, image, carousel), calls to action and landing pages. Group
the angles: pain, proof, price, curiosity, authority.

## 4. What to steal

Five ad angles for the user's offer, each with a hook, the format, and which competitor ad it learned from. Offer to
write them up as ads (`ad-creative-test`, `meta-campaign-builder`) or organic posts.
