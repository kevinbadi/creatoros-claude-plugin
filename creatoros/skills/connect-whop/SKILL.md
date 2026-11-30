---
name: connect-whop
description: "Connect Whop, where Content Rewards pays out, to a Creator OS workspace and confirm the balance shows. Use when the user wants to connect Whop, see where their clipping money goes, set up payouts, or when a rewards tool says Whop isn't connected. Gives them a Whop sign-in link, waits for them to finish, then confirms the connection with their available, pending and all-time earnings."
metadata:
  version: "1"
  group: "Content Rewards"
  title: "Connect Whop"
---

# Connect Whop

Content Rewards pays into the user's Whop account. Connecting it lets Creator OS read the balance so earnings show
next to the clips that made them. It reads only: nothing is withdrawn or moved.

If the plan has several workspaces, call `workspaces_list` first and ask which one, then pass `workspace=<id>` to
every tool below. One Whop login covers every workspace of the plan. On an à la carte plan, pass the workspace
number from `workspaces_map` as `set` on the `rewards_*` tools (default 1).

## 1. Check first

1. `rewards_status`: Whop pays what Content Rewards earns, so if they aren't signed in to Content Rewards yet,
   offer `/connect-rewards` first (it can come after, but say so).
2. `rewards_earnings`. If `connected` is true, show the balance (step 3) and stop.

## 2. Sign in to Whop

1. `rewards_whop_connect`.
2. Give them the `url` to open in their browser. They sign in with the same Whop account their Content Rewards
   email uses, and approve the access. Nothing changes until they finish.
3. Ask them to say when they're done.

## 3. Confirm

`rewards_earnings` again.
- `connected: true`: show available, pending, earned in the last 30 days and all time, exactly as returned. A new
  account shows zeros; that's expected.
- Still `connected: false`: they may have closed the page early or signed in to a different Whop account. Make a
  fresh link with `rewards_whop_connect` and try once more.

## 4. Report

- Whop connected, and the balance lines above.
- Where money comes from: posts past a campaign's view minimum that the brand approves (`/review-status`).
- Next: `/find-campaigns` if they haven't joined one, or `/earnings-report` for the full money view.
