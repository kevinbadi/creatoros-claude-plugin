---
name: client-report
description: "A weekly report per workspace for agencies and their clients: follower growth, top posts, views, DMs and response time, link clicks and leads, what was done this week and next week's plan, ready to send. Use when the user says client report, weekly report, report for my client, send my client an update, or agency reporting."
metadata:
  version: "1"
  group: "Statsy"
  title: "Weekly Client Report"
  beta: "true"
---

# Weekly Client Report

One page a client actually reads.

## 1. Which clients

`workspaces_list` with `all: true`. One report per workspace the user names (or all), each with `workspace=<id>`.

## 2. Pull the week (vs the week before)

- Growth: `get_follower_stats`.
- Content: `get_post_analytics` (posts this week, views, engagement, the top 3).
- Inbox: `inbox_report` `volume` and `response_time`.
- Clicks: `links_list` and `links_stats` for the tracked links.
- Leads and sales signals: `ads_list_leads` if ads run, HighLevel deals if connected (`highlevel_get`).

## 3. Write it

Sections: Highlights (3 bullets with numbers), Growth, Best content (the 3 posts and why they worked), Conversations,
Clicks and leads, What we did, Next week (3 planned moves). Plain language, no jargon, every number from a tool call,
the client's brand name from `smarty_get`.

## 4. Send

Give the report as text ready to paste into an email or doc. Offer to make it weekly: an `agent-workflows` workflow on a
schedule that emails it to the user.
