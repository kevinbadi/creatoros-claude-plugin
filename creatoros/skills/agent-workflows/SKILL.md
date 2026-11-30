---
name: agent-workflows
description: "Chain Creator OS agents and actions into a workflow that runs on its own: when a trigger happens (a comment, a DM, a lead, a post published or failed, a post passing N views, a Clippy clip ready, a link clicked, a schedule), run steps across every agent (post it, reformat it, score it, reply, DM, write in the brand voice, wait, check a condition, email the owner, call a webhook or any API endpoint). Use when the user says when X happens do Y across agents, automate my pipeline, every time a clip is ready post it, or connect these agents. Builds it from a template or from scratch, tests the trigger, turns it on after a yes, and reads its runs."
metadata:
  version: "1"
  group: "Automations"
  title: "Agent Workflows"
  beta: "true"
---

# Agent Workflows

This is a Creator OS skill. Its full playbook loads from your Creator OS account, so it's always the current version:

1. Call the Creator OS MCP tool `skills_get` with `name: "agent-workflows"`.
2. Follow the playbook it returns, step by step, with the Creator OS tools.

The full skill comes with any Creator OS plan, including the free trial. If `skills_get` answers that it's locked,
tell the user to start a trial at https://www.creatoros.ca/subscribe (or sign in), then try again.
