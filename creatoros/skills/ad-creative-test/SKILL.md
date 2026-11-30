---
name: ad-creative-test
description: "Turn a workspace's best content into ad creative and test it. Use when the user wants new ad creatives, ad copy, hooks or headlines, to A/B test ads, or to refresh tired ads. Picks proven organic posts or Clippy clips, writes 3 to 5 copy angles in the brand's voice, builds them as paused ad variants with the network's preview, and turns them on only with the user's yes."
metadata:
  version: "1"
  group: "Ads"
  title: "Ad Creative Test"
  beta: "true"
---

# Ad creative test

Good ad creative is usually content that already worked organically, with copy written for a cold audience.

If the plan has several workspaces, call `workspaces_list` first and ask which one, then pass `workspace=<id>`.

## 1. Know the brand and the offer

`smarty_get`: the pitch, offers (with their links), audiences (pains, wants, objections, words) and voice. Ask which
offer the ads are for if there are several.

## 2. Pick the creative

Candidates, best first:
- Organic winners: `get_post_analytics` (last 60 days, sorted by views) and `ads_best_posts`.
- Clippy clips that scored high: `clipper_list_clips` if the workspace runs Clippy.
Pick 1 to 3 videos or images that are strong in the first 3 seconds and match the offer.

## 3. Write the angles

3 to 5 copy variants for the same creative, each a different angle: the pain, the outcome, proof (a number or a
result), objection handling, curiosity. Each has the primary text, a headline and a call to action. Use the
audience's own words from Smarty. Keep each network's limits:
- Meta: headline + body + link + call to action.
- TikTok: caption only, up to 100 characters, 9:16 video, 5 to 60 seconds.
- LinkedIn: intro text + headline; Company Page only.
- Google Search: headlines of 30 characters, descriptions of 90.
- ChatGPT ads: title 3 to 50 characters, body up to 100.
No em dashes, no claims the brand can't back up.

## 4. Build them paused

For a brand-new campaign, follow the network's campaign builder skill (`meta-`, `tiktok-`, `google-` or
`linkedin-campaign-builder`) and create the variants with `status: PAUSED`. To test new copy inside a running
campaign, `ads_duplicate` the best current ad (copies are created paused on Meta) and change the copy with
`ads_request`. Show `ads_preview` for each variant.

## 5. Launch the test

Show all variants side by side with the budget split (even split; at least the network's daily minimum each).
On the user's yes, turn them on with `ads_set_status` `active`. Tell them to judge after 3 to 5 days or about 50
results per variant, with the `ads-report` skill, and to pause the losers with `ads-optimizer`.
