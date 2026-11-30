---
name: connect-rewards
description: "Sign a Creator OS workspace in to Content Rewards and link its posting accounts there. Use when the user wants to connect Content Rewards, sign in to Content Rewards, link their TikTok, Instagram, YouTube or X for campaigns, or when a rewards tool says they aren't signed in. Sends the emailed sign-in code, verifies it, then links each posting account they want to earn on. They end signed in with their pages linked."
metadata:
  version: "1"
  group: "Content Rewards"
  title: "Connect Content Rewards"
---

# Connect Content Rewards

Content Rewards pays per 1,000 views, but only for posts from accounts linked on it. This skill signs the user in
and links their pages. The user only reads a code from their email and opens sign-in links.

If the plan has several workspaces, call `workspaces_list` first and ask which one, then pass `workspace=<id>` to
every tool below. One Content Rewards login covers every workspace of the plan. On an à la carte plan, pass the
workspace number from `workspaces_map` as `set` on the `rewards_*` tools (default 1).

## 1. Check the sign-in

`rewards_status`. If it is already signed in, say with which account and skip to step 3.

## 2. Sign in with the emailed code

1. Ask for their email: the one their Whop account uses (Content Rewards runs on Whop). A new email makes a new
   account, so check it's the one they want paid on.
2. `rewards_signin_send_code { email }`.
3. Ask them for the code Content Rewards just emailed (check spam if it doesn't show in a minute).
4. `rewards_signin_verify { email, code }` with the same email. It returns the signed-in account.
5. A wrong or expired code: send a new one with step 2 and try again. Never guess a code.

## 3. See which accounts are linked

`rewards_accounts` lists the accounts already linked on Content Rewards next to the connected Creator OS accounts
that aren't linked yet. Show both lists.

If the page they want to earn on isn't even connected to Creator OS, `get_connect_link { platform }` and give them
the `auth_url` first (clipping pays on TikTok, Instagram, YouTube and X).

## 4. Link each account they want to earn on

For each one, ask which, then:
1. `rewards_link_account { platform }` with `tiktok`, `instagram`, `youtube` or `x`.
2. Give them the `url`. They sign in to that network with the login of the page they want linked (if they run
   several pages on one network, they should be logged in to the right one first).
3. When they say they're done, `rewards_accounts` again to confirm it shows as linked.

## 5. Report

- Signed in as: the Content Rewards account.
- Linked: each page with its network. Still unlinked: any they skipped.
- Next: Whop for payouts (offer `/connect-whop` if `rewards_earnings` shows `connected: false`), then
  `/find-campaigns`.
