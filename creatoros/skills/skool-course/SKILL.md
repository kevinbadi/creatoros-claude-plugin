---
name: skool-course
description: "Build a course in the classroom of a Skool community the user owns or admins: outline it with the user (modules and lessons, from their notes, a video transcript or a doc), create it as a private draft, add every module and lesson with its text, video link and resources, show it, then publish or open it up on a yes. Use when the user says make a Skool course, upload my course to Skool, turn this into a Skool classroom, or add lessons to my course."
metadata:
  version: "1"
  group: "Posty"
  title: "Skool Course"
---

# Skool Course

Turn the user's material into a finished course in their Skool classroom. The course stays a private draft that
members can't see until the user says publish.

If the plan has several workspaces, call `workspaces_list` first and ask which one, then pass `workspace=<id>` to every tool below.

## Rules

- Only communities the user owns or admins, shared as read & write, can be changed. Anything else answers
  `admin_only` or `community_read_only`: tell the user and stop.
- Build it as a draft. Never publish, open access or set a price without a separate, explicit yes.
- Skool rate-limits writes (about 30 a minute). A big course is many calls: add lessons one at a time and don't
  retry in a tight loop. On `rate_limited`, wait a minute, then go on.
- Titles are at most 50 characters (resource labels 34). Shorten them yourself and tell the user.
- Never touch courses, modules or lessons the user didn't ask about.

## 1. The community

`skool_list_communities`: the connected Skool account and each shared community with its access and role. Pick
the one the user means (ask when there are several). If Skool isn't connected, or the community isn't shared as
read & write, tell the user to fix it on the Connect page in Creator OS, and stop.

`skool_classroom_courses` with `community` shows what's already there, so the new course doesn't duplicate one.

## 2. The outline

Work from what the user gives you: notes, a doc, a list of videos, or a video transcript they paste. Ask for what's
missing: who the course is for, what they'll be able to do at the end, and which videos go with which lessons.
Files the user has on their computer (a PDF workbook, a template) go through `create_upload_link` then
`get_upload`, whose `med_` id works as a lesson resource `file`.

Write the outline and show it:

- Course: title, one or two sentence description, cover image (optional: a public image URL or `med_` id).
- Modules, in order, each with its lessons in order.
- Each lesson: title, a short summary of its text, its video link (YouTube, Vimeo, Loom or Wistia) if any, and its
  resources (links, or files to download).

If the user wrote their own voice and offers in Smarty, read `smarty_get` and write the lesson text in that voice.
Ask for changes until the user says the outline is right.

## 3. Create the course (private draft)

`skool_classroom_create_course` with `community`, `title`, `description`, and `cover_url` if there is one. Leave
`access` and `published` out: it starts private and a draft. Keep the course `slug` from the result.

## 4. Add modules and lessons

For each module, in order: `skool_classroom_add_module` (`community`, `course`, `title`). Keep its `id`.

For each lesson of that module, in order: `skool_classroom_add_lesson` with `community`, `course`, `module_id`,
`title`, and:

- `content`: the lesson text in markdown (headings, bold, italic, lists, links, quotes, code, images by URL).
- `video_url`: the lesson's video link. If Skool can't read it (`invalid_video`), add the lesson without it and
  list it for the user.
- `resources`: `{ title, url }` for links, `{ title, file }` for files members download (public URL or `med_` id).

A lesson that belongs to no module: leave `module_id` out. If one call fails, say which lesson and go on with the
next; don't start the course over.

## 5. Show it

`skool_classroom_course` with `community` and `course`: show the outline as it is now (modules, lessons, which have
a video and resources) and the course link. Offer fixes with `skool_classroom_update_lesson` (text, video,
resources, move with `module_id` / `position`) or `skool_classroom_update_module`.

## 6. Publish or open access, on a yes

Ask how members should get in and whether to publish now:

- `open`: every member. `private`: only members the user (or a paid tier) grants. `level_unlock` with `level`
  (1 to 9). `buy_now` with `price_cents` (the community needs Skool payments). `time_unlock` with
  `unlock_after_days`.

After an explicit yes, `skool_classroom_update_course` with `community`, `course`, `access` (and its number), and
`published: true`. Confirm with `skool_classroom_courses` and give the course link.

## Deleting

`skool_classroom_delete` (`what`: lesson, module or course) only after a yes. Deleting a module keeps its lessons
unless `delete_lessons` is true. Skool may refuse a whole-course delete from Creator OS
(`skool_email_verification_required`): then offer to set it back to a draft, or tell the user to delete it in Skool
(Classroom, the course's menu, Delete course).
