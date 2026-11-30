---
name: discord-announcements
description: "Run announcements and events in the user's Discord server: post updates with embeds to the right channels, create scheduled events, pin what matters, start discussion threads and give roles. Use when the user says announce in my Discord, post to Discord, create a Discord event, or manage my Discord community."
metadata:
  version: "1"
  group: "Posty"
  title: "Discord Announcements"
  beta: "true"
---

# Discord Announcements

The Discord server as a broadcast channel that feels alive.

If the plan has several workspaces, call `workspaces_list` first and ask which one, then pass `workspace=<id>` to every tool below.

## 1. The server

`discord_get_settings` and `discord_list_channels`: which channels are connected (each is its own account).
`get_connect_link` `discord` to add the server, then `discord_connect_channels` for more channels.

## 2. Announce

Draft the update in the brand voice (`smarty_get`), with a clear title and one call to action (a tracked link,
`?s=discord`). Post with `create_post` with `platforms: ["discord"]`, `account_ids` for the channels, and `discord`
options (embeds with title, description and image, or a poll). Then `discord_pin_message` for the important ones and
`discord_create_thread` to keep the discussion in one place.

## 3. Events

`discord_create_event` for a live session, launch or AMA (name, time, where), then announce it.

## 4. Community

`discord_list_roles` and `discord_set_member_role` for VIPs or buyers. Weekly: suggest a recap post of what happened.
