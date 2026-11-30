---
name: highlevel
description: "Connect a HighLevel (GoHighLevel) sub-account so its CRM works with Creator OS: new contacts, won deals, appointments and paid invoices come in as conversions, ad form leads land in HighLevel as contacts, DM contacts are matched to HighLevel contacts with their messages logged, and a HighLevel tag can become an ad audience. Use when the user says HighLevel, GHL, GoHighLevel, send my leads to my CRM, or sync my CRM. Connects, turns on what the user wants, checks the funnel tag, and backfills past won deals."
metadata:
  version: "1"
  group: "Automations"
  title: "HighLevel CRM"
  beta: "true"
---

# HighLevel CRM

Each HighLevel sub-account (location) connects as one account. Once connected, leads and deals flow both ways.

If the plan has several workspaces, call `workspaces_list` first and ask which one, then pass `workspace=<id>` to every tool below.

## 1. Connect

`get_connect_link` with `platform: "gohighlevel"`. Give the user the `auth_url`: they pick the sub-account on
HighLevel's install screen. `list_accounts` shows it as a `gohighlevel` account once done; use its `account_id` below.

## 2. Choose what flows

`highlevel_get` (settings) shows each switch. Ask the user which they want, then `highlevel_update`:

- `sync_ad_leads`: every lead from their ad lead forms (Meta, TikTok, LinkedIn) is created or updated in HighLevel.
- `sync_contacts` + `log_messages`: people who DM them are matched to HighLevel contacts (phone, then email) or
  created, and each day's messages are logged on the contact.
- `relay_conversions`: new contacts, won deals, appointments and paid invoices come in as conversions.
  `report_to_ads` also sends them to the ad platforms (Ads add-on).

## 3. Tie ad clicks to leads (optional)

`highlevel_get` with `part: "funnels"`: the tracking line to paste into each funnel's Settings, Head tracking code,
and which funnels already carry it. After the user pastes it, `highlevel_act` with `action: "verify_funnel"` and a
live page `url` confirms it.

## 4. Extras

- Past results: `highlevel_act` `backfill_won_deals` sends the last 90 days of won deals as conversions, 50 per call;
  repeat while `remaining` is above 0.
- Ad audience from a tag (Ads add-on): `highlevel_get` `part: "audiences"` lists `targetChoices`; `highlevel_act`
  `sync_tag` with the `tag` and `targets` keeps everyone with that tag as a customer list audience.

Confirm with the user before turning on anything that writes to their CRM or their ad accounts.
