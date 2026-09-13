---
name: edusoho-overview
description: >-
  Router and ground rules for the EduSoho (阔知网校) LMS MCP server. Use whenever
  working with EduSoho: browsing or searching a school's course catalogue, reading a
  syllabus, checking enrolment or learning progress, looking at classrooms, item-bank
  exercises, certificates or VIP tiers, or buying a course. Triggers on "EduSoho",
  "网校", "课程", "教学计划", "班级", "题库", any edusoho_* tool, or a request to find /
  join / track / purchase a course on an EduSoho school.
---

# EduSoho MCP — overview

## Always call this first

```
edusoho_system_capabilities
```

It tells you the school, **which EduSoho identity you act as**, which optional plugins exist
(VIP, discount, reward points), which scopes you hold — and therefore which tools exist at
all — and how much commerce budget remains. Every "why did that 404" and "why is that tool
missing" is answered here rather than discovered painfully.

## Two rules that prevent most mistakes

### 1. You are a specific EduSoho user

EduSoho has no service API key. Your connection is bound to one account, so every
`edusoho_me_*` tool, every enrolment and every order acts **as that account** — not as the
person you are helping.

So: **never say "I've enrolled you"** unless the token really is that person's. If a user
asks to be enrolled or to buy something, say plainly that this connection acts as
`<identity>` and ask whether they want that account enrolled — or whether an administrator
needs to issue them their own token.

Roster and catalogue reads are unaffected.

### 2. Course set ≠ course

| Term | Chinese | What it is |
|---|---|---|
| **Course set** | 课程 | The marketed product — one title, one cover, one category |
| **Course** | 教学计划 | A *teaching plan* inside it, with its own price, tasks and students |

**You enrol in a course, not a course set.** Syllabus, tasks, progress and enrolment all
take a `course_id`. If you have a course-set id, convert it:

```
edusoho_course_set_courses(course_set_id) → the course_id values
```

Passing a course-set id where a course id belongs produces a confusing
`resource_not_found`, not an obvious type error.

## Finding things

```
edusoho_category_tree(group_code="course")          → category_id
edusoho_course_set_search(title=…, category_id=…)   → course_set_id
edusoho_course_set_courses(course_set_id)           → course_id
edusoho_course_overview(course_id)                  → everything, one call
```

`edusoho_course_search` goes straight to enrollable courses; `edusoho_course_set_search`
searches the marketed products. Both take a fuzzy `title` substring — there is no full-text
search, so a short distinctive fragment beats a long phrase.

Prefer the composites when you need breadth:

- `edusoho_course_overview` — course + syllabus + reviews + roster + your membership and
  progress, in one call
- `edusoho_me_dashboard` — profile + courses + classrooms + wallet + coupons + notifications

Both report failed sections under `partial`. **An empty `partial` means everything was
fetched, so absence really is absence.** If a section is listed there, say so rather than
implying the data does not exist.

## Reading results

Lists always use one envelope:

```json
{ "items": [], "count": 0, "total": null, "has_more": false, "next_offset": null, "truncated": false }
```

- `total` is `null` for endpoints that return a bare array. **Never infer completeness from
  it** — read `has_more`.
- `truncated: true` means a cap or the time budget stopped early. Say so, and offer to
  continue from `next_offset`.
- `limit` is how many rows you want (max 500); paging upstream is handled for you.

Errors carry a `structuredContent.error.reason` — branch on that, never on the message
(EduSoho's prose is Chinese and varies by school):

| `reason` | What it means | Do |
|---|---|---|
| `resource_not_found` | No such thing | Check the id — did you use a course-set id where a course id belongs? |
| `api_not_found` | Not on this school | A version or plugin gap. Check capabilities and explain it |
| `session_refreshed_retry_required` | Session expired mid-write | **Re-issue the identical call.** It was deliberately not retried, to avoid duplicating a write |
| `rate_limited` | The school is throttling | Back off. Do not fan out more calls |
| `scope_denied` | Your token lacks the scope | Tell the user an administrator must grant it |
| `unauthenticated` | Credentials rejected | An operator problem — the server already tried re-minting |

## Version gating

Built for EduSoho 21.x+. Older schools lack whole families:

- **≥ 21.1.4** — goods, certificates, item-bank exercises, information-collect
- **≥ 21.2.1** — `edusoho_setting_get` with `type=consult` or `ugc`
- **≥ 8.2.10** — settings, captcha, SMS
- **≥ 8.2.0** — `edusoho_trade_create` (older schools use `edusoho_payment_legacy_create`)

When a tool returns `api_not_found`, check capabilities and explain the version gap rather
than retrying.

## Writes

`edusoho_course_enroll`, `edusoho_classroom_enroll`, `edusoho_favorite_manage` and
`edusoho_learning_event_report` change state on the bound account.

- `edusoho_learning_event_report` with `event="finish"` may **issue a certificate and unlock
  later tasks**. Do not call it speculatively — only when the learner really finished.
- `edusoho_course_unenroll` is destructive: on some schools it triggers a refund and forfeits
  progress, and re-joining a paid course means paying again. Confirm with a human first.

## Buying

Anything that spends money is covered by the **edusoho-commerce** skill. In short: it is a
strict `quote → create → pay` sequence, each step refuses without the previous step's signed
confirmation, and you must show a human the price before charging. If the purchase tools are
not in your tool list, your token has no `commerce` scope — say so rather than looking for a
workaround.
