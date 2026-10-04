---
name: synthesia
description: >-
  Use when generating or managing Synthesia AI videos through the synthesia MCP server — creating a
  video from a script or a published template, checking/polling render status, downloading a finished
  video, listing or deleting videos, browsing templates, uploading image/video assets, or checking the
  Synthesia credit balance. Covers the async create→poll model, the free test-video spend guard, and
  the template-variable workflow.
---

# Synthesia AI Video (MCP)

This server wraps the Synthesia video API. Tools are prefixed `synthesia_`. It is **stateless** —
renders live in your Synthesia workspace, not here.

## The two rules that matter most

1. **Rendering is asynchronous.** `synthesia_video_create` and
   `synthesia_video_create_from_template` return `status:"in_progress"` and an `id` — the video is
   NOT ready. Poll `synthesia_video_get(video_id)` every ~20–30 seconds until `status` is
   `"complete"`, when the `download` URL appears. `"error"` / `"rejected"` are terminal failures.
2. **Credits.** `test` defaults to **true** → a FREE, watermarked preview, **no credits spent**.
   Only pass `test:false` when the user has confirmed they want a final, credit-consuming video.
   Check `synthesia_billing_credits` first if unsure there's balance.

## Which credential is used

The Synthesia workspace is chosen by the **connection's credential** — an `X-Synthesia-Key` header
or the server's default `SYNTHESIA_API_KEY`. It is **never** a tool argument. If a call returns
"No Synthesia API key available", the connection is missing its key.

## Workflows

### Create from a script
1. `synthesia_video_create` with `input: [{ avatar, background, scriptText, avatarSettings:{ style } }]`,
   a `title`, and `test:true` (default) unless a final render is confirmed.
2. Poll `synthesia_video_get` with the returned `id` until `status:"complete"`.
3. Return the `download` URL. Note it is watermarked unless `test` was false.

Common avatar/background: `avatar:"anna_costume1_cameraA"`, `background:"off_white"`,
`avatarSettings:{ style:"rectangular" }`.

### Create from a template
1. `synthesia_template_list` (or use a known id) → pick a template.
2. `synthesia_template_get(template_id)` → read `variables`; note each **name** and **type**.
3. Build `templateData` mapping every variable name → value. Text → string. Image/video → a public
   URL or an uploaded asset id (`synthesia_asset_create`). Keys must match variable names exactly.
4. `synthesia_video_create_from_template(templateId, templateData, test:true …)`.
5. Poll `synthesia_video_get` until `complete`.

### Upload an asset
`synthesia_asset_create(source_url, content_type)` fetches the URL and uploads it, returning an
`id` you can use as a background, avatar audio, or an image/video template variable. Supported
types: `image/jpeg`, `image/png`, `image/svg+xml`, `video/mp4`, `video/webm`.

### Manage videos
- `synthesia_video_list` — browse (paginate with `next_offset`; filter by `source`).
- `synthesia_video_update` — change title / description / visibility (no re-render).
- `synthesia_video_delete` — **permanent**; confirm the id and intent with the user first.

## Reading results

Every tool returns `structuredContent` (typed JSON) plus a text copy. A video record's key fields:
`id`, `status`, `download` (only when complete), `duration`, `visibility`, `test`, `thumbnail`.

## Errors

- Business failures (unknown template, upstream Synthesia error, missing workspace key) come back as
  a normal result with `isError:true` and a message — not an exception.
- `HTTP 401`/`403` from upstream means the workspace key is wrong or lacks access.
- A missing required argument is rejected before the call (validation error).
