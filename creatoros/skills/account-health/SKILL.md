---
name: account-health
description: "Check every connected social account for problems before they break posting: expired logins, missing permissions, disconnected Pages, Instagram publishing limits, and get the reconnect link for each one that needs it. Use when the user says my post failed, check my accounts, reconnect, is everything connected, or something's wrong with my Instagram."
metadata:
  version: "1"
  group: "Posty"
  title: "Account Health"
  beta: "true"
---

# Account Health

Find what's broken and fix it in one pass.

If the plan has several workspaces, call `workspaces_list` first and ask which one, then pass `workspace=<id>` to every tool below.

## 1. Check every account

`list_accounts`, then `get_account_health` (per account with `account_id`). Instagram: how many posts it can still
publish today, `api_read` `/v1/accounts/{acc_id}/instagram/publishing-limit`.

## 2. Report

A table: account, network, status (healthy, needs reconnecting, missing a permission, rate limited) and what it
breaks (posting, DMs, analytics). Healthy ones in one line.

## 3. Fix

For each one that needs it: `get_connect_link` with its `platform` and give the user the `auth_url`. Missing
permissions usually mean reconnecting and ticking every box on the network's screen. Instagram features that need
Facebook Login (hashtag search, audio): say so.

## 4. Confirm

After the user reconnects, run `get_account_health` again and retry any failed posts (`get_post` shows them).
