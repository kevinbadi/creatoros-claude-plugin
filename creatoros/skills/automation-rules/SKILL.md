---
name: automation-rules
description: "Build if-this-then-that rules: when something happens (a post fails, a comment or DM comes in, a lead arrives) do something (email, Slack or Discord alert), on a schedule (check recent posts and boost the ones past 500 likes), or over ads (pause losers, raise budgets on winners). Use when the user says if this then that, alert me when, automatically boost, pause my ads when, automation rule, or kill switch for my ad rules. Previews and backtests before anything runs, tests on a sample, then turns it on after a yes. Also saves and installs templates."
metadata:
  version: "1"
  group: "Automations"
  title: "If This Then That"
  beta: "true"
---

# If This Then That

Automation rules watch for something and act on it. Three kinds:

- **Event**: a trigger like `post.failed`, `comment.received`, `message.received`, `lead.received`, with a filter,
  then steps such as `notify.send` (email, Slack, Discord).
- **Scheduled**: `{ trigger: { type: "schedule", every: "1h" }, subjects: { each: "post", publishedWithin: "3d" } }`,
  a filter on the post's numbers, then steps (notify, `ads.boost_post`).
- **Ad rule**: subjects over campaigns, ad sets or ads with metric conditions, then ad steps (`ads.pause`,
  `ads.change_budget`). Ad rules and boosts need the Ads add-on and spend real money.

For a reply to a DM or a comment, use Chatty or a DM flow (`dm-flows`); for a drip of messages, `dm-sequences`; to
chain several agents (a clip is ready, post it, score it), `agent-workflows`.

If the plan has several workspaces, call `workspaces_list` first and ask which one, then pass `workspace=<id>` to every tool below.

## 1. Learn the shape

`automation_rules_catalog`: every trigger with the facts a filter can compare, steps, conditions, limits and
approval steps. Build the rule from it, never from memory. A ready-made one may fit:
`automation_templates_get` with a `library_id` (e.g. `stop_losers`), or the workspace's own saved ones from
`automation_templates_list`.

## 2. Draft and check it (nothing runs yet)

1. Write the rule in plain words for the user: when, what it checks, what it does, how often at most (`limits`).
2. `automation_rules_preview` with the rule: what it would match and do right now.
3. Ad rules and scheduled boosts: `automation_rules_backtest` with the rule and `days` (e.g. 14): what it would have
   done each day. Show the user the money it would have moved.

## 3. Save it paused, then test

1. `automation_rules_create` with `status: "paused"`.
2. `automation_rules_test` with `sample: true` gives a sample event for it; edit it to a realistic case and call
   `automation_rules_test` with that `event` (or `subject_id` for one post, ad or contact). It says whether it would
   run and the steps it would take. Nothing is sent.

## 4. Turn it on

Ask for an explicit yes (for ad rules, say which ads it can change and by how much). Then
`automation_rules_set_status` with `status: "active"`. Rules with an approval step hold each change for a person:
`automation_rules_approvals` lists them, `automation_rules_decide` approves or rejects one after the user decides.

## 5. Watch it

- `automation_rules_runs`: each time it acted, with its steps (`run_id` for one run).
- `automation_rules_history`: every check, including the ones that did nothing.
- `automation_rules_actions`: everything the workspace's rules did, newest first.

Change it with `automation_rules_update`, pause with `automation_rules_set_status`, delete with
`automation_rules_delete` (on an explicit ask).

## Stop every ad rule at once

`automation_controls_get` shows this workspace's ad accounts and whether their rules are stopped.
`automation_controls_set` with `paused: true` stops every ad rule at once (each keeps its status, so `false`
resumes exactly the active ones). Use it when the user says stop everything, or something looks wrong with spend.

## Templates

Save a setup that works to reuse it on another account or share it: `automation_templates_save` with
`{ name, from: { automationIds: [...] } }` (account-specific values become inputs; `visibility: "link"` makes a share
link). Install one with `automation_templates_install` (`template_id`, `share_token` or `library_id`, plus `inputs`);
the automations it creates stay paused unless `status: "active"`.
