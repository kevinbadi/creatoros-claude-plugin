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

Creator OS workflows connect agents: a trigger, then steps that each call an agent or an endpoint, passing data along
with `{{trigger.x}}` and `{{steps.<id>.x}}`. For a DM conversation use `dm-flows`; for alerts, scheduled checks and ad
rules, `automation-rules`.

If the plan has several workspaces, call `workspaces_list` first and ask which one, then pass `workspace=<id>` to every tool below.

## 1. Pick the shape

`workflows_catalog`: every trigger with the data it carries, every step, the templating and condition syntax, and
the ready-made templates. If a template fits (e.g. post every clip over a score, thank everyone who comments),
start there: `workflows_from_template`.

## 2. Build it

Describe it to the user in plain words first. Then `workflows_create` with the trigger and steps. Keep it short:
one trigger, the fewest steps that do the job, a `condition` step before anything that posts or messages people,
and `notify` to email the owner when something needs them. Brand-voice text comes from an `ai_write` step.

## 3. Test

`workflows_test_trigger`: the newest real events this trigger would have fired on, with their data, so the user sees
what the steps will receive. Nothing runs. `workflows_run` runs it once now on demand (it does what its steps do,
so only after a yes).

## 4. Turn it on and watch

Explicit yes, then `workflows_set_status` `active`. It only reacts to new events from then on.
`workflows_runs` and `workflows_run_get` show each run's steps and outputs. Change with `workflows_update`, pause with
`workflows_set_status`, delete with `workflows_delete` on an explicit ask.
