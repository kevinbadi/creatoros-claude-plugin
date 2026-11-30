---
name: whatsapp-templates
description: "Write WhatsApp message templates that Meta approves (marketing, utility or authentication), with variables and buttons, submit them for review, and check their status. Use when the user says create a WhatsApp template, my template was rejected, I need a template for a broadcast, or message customers outside the 24 hours."
metadata:
  version: "1"
  group: "Chatty"
  title: "WhatsApp Templates"
  beta: "true"
---

# WhatsApp Templates

This is a Creator OS skill. Its full playbook loads from your Creator OS account, so it's always the current version:

1. Call the Creator OS MCP tool `skills_get` with `name: "whatsapp-templates"`.
2. Follow the playbook it returns, step by step, with the Creator OS tools.

The full skill comes with any Creator OS plan, including the free trial. If `skills_get` answers that it's locked,
tell the user to start a trial at https://www.creatoros.ca/subscribe (or sign in), then try again.
