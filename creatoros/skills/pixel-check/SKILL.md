---
name: pixel-check
description: "Check that ad tracking works: Meta pixel, TikTok pixel, LinkedIn Insight Tag and Google conversion tracking. Use when the user asks if their pixel is set up, why conversions show zero, before launching a conversions or sales campaign, or wants to install tracking on their site. Lists each pixel, whether it fired recently, which events it sees, and gives the install code when it's missing."
metadata:
  version: "1"
  group: "Ads"
  title: "Pixel Check"
  beta: "true"
---

# Pixel check

Conversion campaigns optimize on what the pixel reports. No firing pixel means the network optimizes blind.

If the plan has several workspaces, call `workspaces_list` first and ask which one, then pass `workspace=<id>`.

## 1. List the tracking

`ads_list_connections`, then for each ad connection `ads_read` `/v1/accounts/{account_id}/tracking-tags` (TikTok and
LinkedIn also take `{ adAccountId }`). Each tag has its id, name, status and the events it has seen.

## 2. Judge each one

- **Firing:** an event in the last 24 hours. Good.
- **Quiet:** installed but nothing recent. Ask the user to visit their site (and, for purchase or lead events,
  complete a test) and check again in 15 minutes.
- **Missing:** no tag on the ad account. `ads_read` `/v1/accounts/{account_id}/tracking-tags/{tagId}` returns the
  install code for an existing tag; to create one, `ads_request` POST to the same tracking-tags path.
- **Events:** for a sales campaign it must see a purchase event; for leads, a lead or registration event. List the
  events the campaign goal needs that the pixel hasn't seen.

Conversion destinations (which events a campaign can optimize for): `ads_read`
`/v1/accounts/{account_id}/conversion-destinations`.

TikTok: a campaign takes the tag's numeric `id` as the pixel id, never the CCC3... code, and the pixel's own event
names (e.g. `SHOPPING` for purchases).

## 3. Report

A table: network, pixel, status (firing, quiet, missing), events seen, what's missing for their goal. For anything
missing, give the install steps: where the code goes (site header, or the Shopify / WordPress integration), and how
to confirm it fired. Don't install code on the site yourself.
