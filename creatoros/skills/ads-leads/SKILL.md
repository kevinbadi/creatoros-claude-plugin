---
name: ads-leads
description: "Pull and work the leads from Meta lead-form ads. Use when the user asks about their leads, wants to see, export, sort or follow up with people who filled in a lead form, or asks which ads bring the best leads. Lists new leads with their answers, scores them against the brand's ideal customer, drafts follow-up messages, and reports cost per lead by form."
metadata:
  version: "1"
  group: "Ads"
  title: "Ads Leads"
  beta: "true"
---

# Ads leads

If the plan has several workspaces, call `workspaces_list` first and ask which one, then pass `workspace=<id>`.

## 1. Get the leads

1. `ads_list_connections`, then pick the Meta connection.
2. `ads_read` `/v1/ads/lead-forms` with `{ accountId }` to list the forms.
3. `ads_list_leads` with `account_id` (and `form_id` for one form): name, email, phone and the form answers,
   newest first. Default to the last 7 days.

No Meta connection or no forms: say so and offer the `meta-campaign-builder` skill (objective leads, instant form).

## 2. Sort them

`smarty_get` for the audiences and offers. Score each lead hot, warm or cold from the form answers against the ideal
customer (budget, timeline, role, the need they stated). Say why in a few words. Never invent an answer the lead
didn't give.

## 3. Follow up

For hot and warm leads, draft a short first message each (email or text, the brand's voice from Smarty, one
question at the end, the matching offer's link). Show the drafts; don't send anything from this skill. If they want
a list for their CRM or email tool, give it as a CSV block: name, email, phone, form, date, score, notes.

## 4. Cost per lead

`ads_get_overview` for the lead campaigns: spend and leads per campaign and per form, and cost per lead. Point out
the form or ad bringing the most hot leads, not just the most leads.

Leads hold personal data: show them only to the user, and don't paste them anywhere else.
