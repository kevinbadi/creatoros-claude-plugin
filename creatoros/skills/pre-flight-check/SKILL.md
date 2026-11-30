---
name: pre-flight-check
description: "Check a post before it goes out so it doesn't fail or flop: caption length and hashtag limits per network, media size, length and format per network, broken links, and the brand's rules. Use before scheduling anything important, or when the user says check my post, will this work on TikTok, is my video the right size, or why did my post fail."
metadata:
  version: "1"
  group: "Posty"
  title: "Pre-Flight Check"
  beta: "true"
---

# Pre-Flight Check

Catch what would fail or look wrong, network by network.

If the plan has several workspaces, call `workspaces_list` first and ask which one, then pass `workspace=<id>` to every tool below.

## 1. Run the checks

- `validate_post` with the `content`, `platforms` (each target) and `media_items`: per-network problems (too long,
  wrong media, missing title for YouTube...).
- `validate_post` with `media_url` for one file.
- `check_caption_length` for the exact character counts per network.

## 2. Read it like an editor

Beyond the rules: does the first line hook, is the link in a clickable place (a caption link on Instagram isn't, use
`first_comment` or a bio link), hashtags under the network's cap, the brand's rules from `smarty_get` (never claims,
banned words), and any link turned into a tracked link (`tracked-links`).

## 3. Fix list

Per network: pass, or what to change, with the fixed caption ready. On a yes, schedule it (`schedule-post`).

## 4. A post that failed

`get_post` shows the error per network: explain it in plain words and fix it (reformat with `post-everywhere`,
reconnect with `account-health`).
