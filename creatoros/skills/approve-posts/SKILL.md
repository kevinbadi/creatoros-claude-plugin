---
name: approve-posts
description: "Turn on post approvals for a workspace, so posts made by agents (this chat, Posty, Clippy) wait for a person's sign-off before they go out, then review the queue and approve or reject. Off by default: most creators post and learn from the numbers. Use when the user says I want to approve posts first, review before publishing, approval queue, a client or creator must sign off, or show me what's waiting for approval. Also turns approvals off again."
metadata:
  version: "2"
  group: "Posty"
  title: "Approve Posts"
---

# Approve Posts

This is a Creator OS skill. Its full playbook loads from your Creator OS account, so it's always the current version:

1. Call the Creator OS MCP tool `skills_get` with `name: "approve-posts"`.
2. Follow the playbook it returns, step by step, with the Creator OS tools.

The full skill comes with any Creator OS plan, including the free trial. If `skills_get` answers that it's locked,
tell the user to start a trial at https://www.creatoros.ca/subscribe (or sign in), then try again.
