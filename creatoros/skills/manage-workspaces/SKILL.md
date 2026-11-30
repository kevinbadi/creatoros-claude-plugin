---
name: manage-workspaces
description: "Manage Workspaces: see every workspace on the account with the socials in each, create, rename or delete a workspace, and move a social account from one workspace to another. Use when the user says list my workspaces, which socials are in which workspace, make a new workspace for a client or niche, rename a workspace, delete a workspace, or move my TikTok to the other workspace."
metadata:
  version: "1"
  group: "Get started"
  title: "Manage Workspaces"
---

# Manage Workspaces

A workspace is one client, brand or niche: its own socials, inbox, calendar, Smarty, Clippy and API key. This skill
shows them all and sets them up. Deleting and moving always wait for the user's go.

## What you need

A Creator OS connection (MCP). Agency plans have a workspace count; à la carte plans have numbered workspaces
(sets) that share one plan.

## See them

1. `workspaces_list { all: true }`: every workspace on the account, each with its socials (acc_ ids, platform,
   username) and which one this key belongs to.
2. One workspace in detail: `workspaces_accounts { workspace_id }`.
3. À la carte plans: `workspaces_map` also shows each workspace's number, the shared Content Rewards / Whop logins,
   and how many accounts of each network the plan holds.

Show it as a short table: workspace, socials in it, which one is this key's.

## Create

- Agency and Creator plans: `workspaces_create { name }` (2 to 50 characters). A full plan answers
  `workspace_limit_reached`: tell the user the plan's limit.
- À la carte plans: `workspaces_add { name }` (free, an empty group; it returns its number).
- Then connect socials into it (`get_connect_link` from that workspace) or move existing ones in (below).

## Rename

- `workspaces_update { workspace_id, name }`, or on à la carte `workspaces_rename { workspace, name }` (an empty
  name goes back to "Workspace N").

## Move a social

1. Find the account's acc_ id (`workspaces_list { all: true }`) and the target workspace.
2. Confirm with the user: "Move @handle (TikTok) from Workspace A to Workspace B? Its scheduled posts stay on it."
3. `workspaces_move_account { account_id, workspace_id }` (or `workspace: <number>` on à la carte).
4. Check with `workspaces_accounts` on the target.

A move across different plans is refused. If the target already holds that same account from before, the move is
remembered on our side instead and still works.

## Delete

1. Show what goes with it: its socials are disconnected, and its posts, inbox and agents are removed. It can't be
   undone, it can't be this key's own workspace, and the default workspace goes last.
2. Ask for an explicit yes with the workspace name.
3. `workspaces_delete { workspace_id }`, or on à la carte `workspaces_remove { workspace }` (only when it's empty:
   move or disconnect its accounts first).

## Common problems

- **A key works in one workspace only:** to post or read in another, use that workspace's own key (Settings) or
  the plan's key with `?workspace=`.
- **workspace_limit_reached:** the plan is full; upgrade or delete one first.
