---
name: ads-setup
description: "Get a Creator OS workspace ready to run ads. Use when the user wants to start running ads, connect an ad account (Meta, Google, TikTok, LinkedIn, X or ChatGPT ads), or asks why their ads tools don't work. Checks the Ads add-on, connects each network, picks the ad account, checks billing and tracking, and ends with what's ready and what's missing."
metadata:
  version: "1"
  group: "Ads"
  title: "Ads Setup"
  beta: "true"
---

# Ads setup

Get the workspace from nothing to "ready to launch", one network at a time. Nothing here spends money, but
connecting a network adds a billable ad connection, so ask before each connect.

If the plan has several workspaces, call `workspaces_list` first and ask which one, then pass `workspace=<id>`.

## 1. Check the add-on

Call `ads_list_connections`. A 402 `ads_addon_required` means the workspace has no Ads add-on: tell the user it's
$19.99/month on the Ads page of the web app (agency plans include one set of ad accounts) and stop.

## 2. Pick the networks

Ask where they want to advertise. Suggest from what they already post: Instagram and Facebook posts mean Meta,
TikTok videos mean TikTok, YouTube means Google, a Company Page means LinkedIn. ChatGPT ads (OpenAI) are US
businesses only.

## 3. Connect each one

For each network not already in `ads_list_connections`, confirm with the user, then call `ads_get_connect_link`
with `network` (meta, google, tiktok, linkedin, x, openai).
- `already_connected: true`: it connected at once (Meta through a Page with ads access, LinkedIn through the
  connected LinkedIn account). Say so.
- Otherwise give them the link, wait for them to finish, and call `ads_list_connections` again to confirm.
- X needs the X posting account connected first; LinkedIn needs the LinkedIn account; OpenAI asks for an API key
  on the Ads page.

## 4. Check each ad account

`ads_list_ad_accounts` with the connection's `account_id`. For each, report currency, status and billing:
- A disabled or unsettled account can't spend: send them to the network's billing page.
- Meta's `billingStatus: missing` only means no card on file; prepaid funds still work. Don't flag it.
- Meta: `ads_list_instagram_identities` shows which Instagram account ads run as. If none, Instagram placements
  and Instagram boosts won't work until the Instagram account is linked to the Page in Meta Business settings.
- TikTok: `ads_tiktok_identities`. Spark boosts of their own videos need the TikTok account listed there.

## 5. Check tracking

Load the `pixel-check` skill and run it for each connection. Conversions campaigns need a firing pixel.

## 6. Report

A short table per network: connected, ad account (currency), billing ok, tracking ok, ready yes/no, with the one
thing to fix on any row that isn't ready. Then offer the next step: `boost-winners` for the quickest first ad,
or the network's campaign builder (`meta-`, `tiktok-`, `google-`, `linkedin-campaign-builder`) for a full campaign.
