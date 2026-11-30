---
name: ads-audiences
description: "Build and use custom ad audiences: customer lists, retargeting and lookalikes on Meta, Google, TikTok and X. Use when the user wants to retarget people, advertise to their email list or customers, exclude existing customers, or find people like their best customers. Creates the audience, uploads the list, and wires it into a campaign."
metadata:
  version: "1"
  group: "Ads"
  title: "Ads Audiences"
  beta: "true"
---

# Ads audiences

If the plan has several workspaces, call `workspaces_list` first and ask which one, then pass `workspace=<id>`.

## 1. See what exists

`ads_list_connections`, `ads_list_ad_accounts`, then `ads_list_audiences` with the connection's `account_id`:
customer lists, website and lookalike audiences already there, with their sizes.

## 2. Pick the play

Explain the options in plain words and recommend one:
- **Customer list:** advertise to (or exclude) people already on their email list. Best for winning back past
  customers or upselling. Needs a list of emails from the user.
- **Exclude buyers:** add the customer list as an exclusion so prospecting ads don't pay to reach people who
  already bought.
- **Lookalike:** people similar to the customer list (Meta). Best for prospecting once the list has 1,000+ people.
- **Website retargeting:** people who visited the site, from the pixel. Run the `pixel-check` skill first.

## 3. Build it

Customer list:
1. `ads_create_audience` with `account_id`, `ad_account_id` and a clear `name` (e.g. "Customers 2026-11").
2. `ads_add_audience_users` with the `audience_id` and up to 10,000 `emails` per call (split bigger lists). Emails
   are hashed before they leave Creator OS's provider. Only upload emails the user has permission to use for ads.
3. Lists take a few hours to match; the size shows in `ads_list_audiences` once it has.

Lookalike and website audiences: `ads_request` POST `/v1/ads/audiences` with the type the network supports; read the
response and report the new `aud_` id.

## 4. Use it

Pass the `aud_` id as `audience_id` to `ads_create_ad`, or follow the network's campaign builder skill, which takes
saved audiences in its audience step. Networks need a minimum match (Meta about 100 people) before an audience can
run: if it's too small, say so.
