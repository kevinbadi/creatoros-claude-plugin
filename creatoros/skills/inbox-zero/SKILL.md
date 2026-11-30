---
name: inbox-zero
description: "Clear the DM inbox: count what's waiting, sort every unread thread by what it needs (a sale, a question, a fan, spam), draft replies in the brand's voice, send the ones the user approves, then mark everything read and archive what's done. Use when the user says clear my DMs, inbox zero, what's waiting in my inbox, or help me catch up on messages."
metadata:
  version: "1"
  group: "Chatty"
  title: "Inbox Zero"
  beta: "true"
---

# Inbox Zero

This is a Creator OS skill. Its full playbook loads from your Creator OS account, so it's always the current version:

1. Call the Creator OS MCP tool `skills_get` with `name: "inbox-zero"`.
2. Follow the playbook it returns, step by step, with the Creator OS tools.

The full skill comes with any Creator OS plan, including the free trial. If `skills_get` answers that it's locked,
tell the user to start a trial at https://www.creatoros.ca/subscribe (or sign in), then try again.
