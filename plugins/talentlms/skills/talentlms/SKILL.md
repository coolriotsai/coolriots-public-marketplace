# TalentLMS MCP Skill

## Purpose

Use this skill when administering a TalentLMS portal through the `talentlms-mcp-server` — onboarding learners, enrolling them on courses, reporting progress, and winding down access.

The server is a **stateless wrapper** over the TalentLMS API: 49 atomic `talentlms_*` tools. It holds no session and does no orchestration. The agent supplies the account context on every call, sequences the tools, and carries ids between steps.

This skill covers ordinary LMS administration. It is not a substitute for the portal owner's judgement on who should have access to what.

## Core operating principle

The tools are atomic building blocks; **the agent sequences them**. The server will not stop you doing something destructive or duplicative — the guard rails are here, not in the API.

The agent decides *who*, *which course*, and *what dates*. The server executes single, deterministic API calls.

## Two different credentials — do not confuse them

| Credential | What it gates | Where it goes |
|---|---|---|
| **Inbound key** | access to this MCP server | `Authorization: Bearer <TALENTLMS_MCP_KEY>` |
| **Upstream `api_key` + `domain`** | the TalentLMS portal itself | per tool call, or defaulted from env |

A 401 from the MCP server means the inbound key is wrong. An upstream auth error means the portal `api_key`/`domain` is wrong. They fail differently — read the error before swapping the wrong one.

## Golden rules

1. **Always dedup before create.** `talentlms_create_user` does **not** dedupe — it will happily create a second account for the same person. Call `talentlms_list_users` with `email` first (a single fast v1 lookup) and reuse the id if it exists.
2. **`status` is mandatory on update.** `talentlms_update_user` is rejected without `status`, even when you only want to move a `deactivation_date`. Read the current status with `talentlms_get_user` and pass it back.
3. **Pass plain URLs for redirects.** `redirect_url` (password reset) and `logout_redirect` / `course_completed_redirect` (goto course) are base64-encoded for you — do not pre-encode.
4. **Deletes are permanent.** `talentlms_delete_user` and `talentlms_delete_course` are irreversible on TalentLMS. Prefer a dated deactivation where history matters, and confirm with the human before any delete.
5. **Carry the account context.** The server keeps no state — every call needs `api_key` + `domain` (or the configured default) plus the ids returned by prior calls.

## Canonical workflow — CRM-triggered onboarding

```
CRM / HR event (new hire, new client, renewal)
   │
   1. Dedup      talentlms_list_users (by email)
   │             └─ exists? reuse the id ──┐
   2. Create     talentlms_create_user     │  (skip if reused)
   3. Enrol      talentlms_enroll_user  ◄──┘
   4. Optional   talentlms_goto_course     (one-time SSO deep link)
   5. Progress   talentlms_get_course_progress / talentlms_get_user_courses
   6. Offboard   talentlms_update_user (dated deactivation)  ← preferred
                 or talentlms_unenroll_user / talentlms_delete_user
```

Report back which branch you took at step 1 — "created" and "reused an existing account" are materially different outcomes for the person asking.

## Reporting progress

| Question | Tool |
|---|---|
| One learner, one course | `talentlms_get_course_progress` |
| One learner, all courses | `talentlms_get_user_courses` |
| Course-wide roster + progress | `talentlms_get_course` |
| Portal-wide counts | `talentlms_get_statistics` |

Fields to read: `completion_status`, `completion_percentage`, `completed_on`, `enrolled_on`, `total_time`.

Several progress reads go through the **legacy v1 API** because v2 omits enrolled-user progress. That is a documented stopgap, not a fault — do not report it as an error.

## Reading results

Every result is a JSON object in `structuredContent`, with a text copy alongside. If a client shows `structuredContent` empty, read the `text` content — same JSON.

- List/search → `{ count, total, source, users: [...] }`. The `email` fast path returns just the matched user, or `count: 0`.
- Bodyless success (delete, password reset, some enrols) → `{ success: true, status }`. TalentLMS returns 204 with no body; the client normalises it.

In BeX/OEL, address fields directly: `@onboard_user.output.id`, `@progress.output.completion_status`.

## Error handling

- `-32601` unknown tool — check the tool name against the 49 `talentlms_*` tools.
- `-32602` validation error — a declared required field is missing or empty. The message names it.
- `isError: true` in an otherwise normal result — a business or upstream failure (e.g. TalentLMS rejected the call). Read the text, fix the input, retry. Do not treat it as a transport fault.

## Related

- Server-served prompts: `getting_started`, `onboard_user`, `check_progress`, `offboard_user` — available to any MCP client via `prompts/list`.
- Full reference: `USER-GUIDE.md` in this server's directory.
