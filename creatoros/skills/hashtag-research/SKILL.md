---
name: hashtag-research
description: "Research Instagram hashtags: pull the top and most recent posts for each tag, see what the winners have in common (format, hook, length, caption), score which tags are worth using, and turn it into post ideas. Use when the user asks which hashtags should I use, research a hashtag, what's working under #x, or trend research on Instagram."
metadata:
  version: "1"
  group: "Scrolly"
  title: "Hashtag Research"
  beta: "true"
---

# Hashtag Research

Real posts behind each hashtag, not a list of guesses.

If the plan has several workspaces, call `workspaces_list` first and ask which one, then pass `workspace=<id>` to every tool below.

## 1. Pick the tags

From the user, or 5 to 8 drafted from `smarty_get` (pillars, audiences): a mix of broad, niche and branded.

## 2. Pull the posts

`instagram_hashtag_search` per tag (an Instagram account connected with Facebook Login; if it says it needs that login,
tell the user to reconnect Instagram choosing Facebook). Each gives top and recent posts.

## 3. Read the winners

For each tag's top posts: format (Reel, carousel, photo), the hook (first line or first frame), length, caption style,
how recent. Note what repeats across the top posts.

## 4. Score the tags

Per tag: how active (recent posts per day), how big the top posts are, how close they are to the brand. Label each
use, maybe or skip, with one line why.

## 5. Ideas

Five post ideas that copy what wins under the best tags, in the brand's angle, each with the tags to use. Offer to
draft them (`content-plan`) or study a winner closer (`study-winners`).
