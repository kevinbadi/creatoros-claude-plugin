---
name: audience-demographics
description: "Show who follows each connected account: age, gender, country and city on Instagram, TikTok and YouTube, country and city on Facebook, job function, seniority, industry and company size on LinkedIn company pages. Use when the user asks who their followers are, where their audience lives, what ages or genders follow them, or who their content should be for. Summarises each account and says what it means for content, posting times and offers."
metadata:
  version: "1"
  group: "Statsy"
  title: "Audience Demographics"
---

# Audience Demographics

Describe who follows each account and turn it into decisions about content. Every figure comes from a tool call;
if a network gives nothing, say why.

If the plan has several workspaces, call `workspaces_list` first and ask which one, then pass `workspace=<id>` to every tool below.

## 1. List the accounts

`list_accounts`: keep each account's platform, username and acc_ id. Ask whether to cover all of them or one.

## 2. Pull each account's audience

- **Instagram:** `instagram_demographics` with `account_id` (followers by default; `breakdown` age, gender,
  country, city; `timeframe` this_month or this_week). Call it a second time with
  `metric: "engaged_audience_demographics"` to see who actually engages. Needs 100+ followers, top 45 entries
  per breakdown, up to 48 hours behind. Add `instagram_online_followers` for when they are online.
- **TikTok:** `tiktok_demographics` with `account_id`. Shares of followers from 0 to 1 (not counts). Needs 100+
  followers, Analytics on in the TikTok app and at least one video. A 412 means reconnect the account
  (`get_connect_link` with platform tiktok, which the user opens).
- **YouTube:** `youtube_demographics` with `account_id` (channel level, or `from_date` / `to_date`): age and
  gender as viewer percentages, country as view counts. Viewers, not subscribers, signed-in only.
- **Facebook Page:** `facebook_demographics` with `account_id`: country and city only. Meta no longer gives age
  or gender for Pages.
- **LinkedIn:** `linkedin_demographics` with `account_id` for company pages only (job function, seniority,
  industry, company size, and `breakdown` country,region when asked). Personal profiles have no follower
  demographics.
- **X, Threads:** no demographics through the API; say so.

## 3. Work it out

- Per account: the top 2 age bands with their share, the gender split, the top 5 countries and top 5 cities.
- Followers vs engaged (Instagram): where they differ, the engaged group is who the content is really landing with.
- Across accounts: is it one audience or several? A TikTok skewing 18 to 24 next to an Instagram skewing 25 to 34
  often wants different hooks.
- If `smarty_get` has audiences, compare: does the real audience match who the brand thinks it is for?

## 4. Report and what it means

1. A short card per account: who follows, where they are, how fresh the data is.
2. What it means for content: topics, references and language that fit those ages and places; whether captions
   should assume a non-English share; whether a city cluster suggests local content or events.
3. Posting times: the main countries' timezones (and Instagram's online-by-hour), turned into 2 or 3 slots.
4. Offers: if the audience differs from Smarty's audiences, suggest updating them (`smarty-brand-kit` skill)
   only with the owner's yes.

Offer `post-demographics` to see which posts reached a different audience, and `social-analytics` for growth.
