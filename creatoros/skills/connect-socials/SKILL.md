---
name: connect-socials
description: "Connect Your Socials: the first step in Creator OS. Connect Instagram, TikTok, YouTube, Facebook, LinkedIn, X and Threads (plus Discord, Slack, WhatsApp, WordPress or Shopify) to the right workspace with a sign-in link, confirm each one landed, and fix any that dropped. Use when the user says connect my accounts, link my Instagram, add my TikTok, get started, set up Creator OS, reconnect my X, or why is an account disconnected."
metadata:
  version: "1"
  group: "Get started"
  title: "Connect Your Socials"
---

# Connect Your Socials

Every agent works on the accounts connected to a workspace, so this comes first. Each network connects with its own
sign-in link: the user opens it, signs in on that network, and the account lands in the workspace. Nothing is
posted while connecting.

## What you need

A Creator OS connection (MCP or an API key) on the workspace the accounts belong to. Several clients or niches? Set
up the workspaces first (`manage-workspaces`), then connect each workspace's accounts from it.

## Steps

1. **See what's there.** `list_accounts`: every account already connected (platform, username, acc_ id) and any
   that are disconnected. Ask which networks the user wants to add.
2. **One link per network.** `get_connect_link { platform }` for each: instagram, tiktok, youtube, facebook,
   linkedin, twitter (X), threads; also discord, slack, whatsapp, wordpress, shopify (needs `shop`, the
   your-store.myshopify.com address) or gohighlevel. Give the user the `auth_url` to open in their browser.
3. **What they'll see:**
   - **Instagram:** sign in with Instagram, or with Facebook when the account is linked to a Facebook Page (needed
     for hashtag search, trending audio and some insights).
   - **Facebook and LinkedIn:** after signing in, a page picker: choose the Page (Facebook) or the company page or
     personal profile (LinkedIn).
   - **TikTok:** a personal or business account both work.
   - **YouTube:** the Google account that owns the channel.
   - **Slack and Discord:** pick the channel; each channel is one connected account.
4. **Confirm.** When the user says done, `list_accounts` again and show each new account with its username. One
   didn't land? Send its link again.
5. **Check health.** `get_account_health` for the new accounts: anything that needs a reconnect or is missing a
   permission shows up here.

## Then

- `smarty-brand-kit`: teach Smarty the brand, so every agent writes in its voice.
- `social-analytics`: see where each account stands.
- `post-everywhere` or `schedule-post`: the first post.

## Common problems

- **Account shows disconnected:** its login expired or the password changed. `get_connect_link` for that network
  again and sign in; the account keeps its history.
- **Wrong workspace:** move it with `workspaces_move_account` (see `manage-workspaces`) instead of reconnecting.
- **Instagram missing hashtag search or audio:** reconnect it through Facebook (step 3).
- **The plan's account limit:** some plans count accounts per network; the link answers with the limit. Add slots
  on the Connect page or remove an account first.
