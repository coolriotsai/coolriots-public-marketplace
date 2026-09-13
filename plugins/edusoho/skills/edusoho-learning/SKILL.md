---
name: edusoho-learning
description: >-
  Working with EduSoho (阔知网校) course content and learner records — reading a syllabus,
  inspecting tasks, reporting learning progress, checking completion, enrolling, managing
  favourites, classrooms, item-bank exercises and certificates. Use for "what's in this
  course", "how far along am I", "mark this lesson done", "who's enrolled", "enrol me",
  "课程目录", "学习进度", "证书", or any edusoho_course_items / edusoho_task_get /
  edusoho_learning_event_report / edusoho_me_course_progress call.
---

# EduSoho learning & progress

## Get the ids right first

Enrolment, syllabus, tasks and progress all take a **`course_id`** — a *teaching plan*
(教学计划), not a course set (课程). If you have a course-set id:

```
edusoho_course_set_courses(course_set_id) → course_id
```

A course-set id used where a course id belongs returns `resource_not_found`, which reads
like "no such course" rather than "wrong kind of id".

## Reading a course

```
edusoho_course_overview(course_id, item_limit=…, review_limit=…, member_limit=…)
```

One call for the course, syllabus, reviews, roster, and — if the bound account is enrolled —
its membership and progress. Prefer it over five separate calls.

For the syllabus alone:

```
edusoho_course_items(course_id, only_published=true, limit=…)
```

Each entry is a `chapter`, `unit`, or `task`. Only `task` entries are learnable; chapters and
units are structure. A long course can have hundreds of entries — **check `truncated` before
telling someone you listed the whole syllabus**, and offer to continue from `next_offset`.

Then per task:

```
edusoho_task_get(course_id, task_id)
```

Gives the type (video, live, document, quiz…), length, free/optional flags, `lock` (a
prerequisite is unfinished), and the learner's own `result`.

## Reporting progress

```
edusoho_learning_event_report(course_id, task_id, event="doing"|"finish", last_time=<unix seconds>)
```

- `last_time` is **required** for `doing` and `finish` — EduSoho uses it to compute elapsed
  learning time. Pass Unix *seconds*, not milliseconds.
- Omit `task_id` for a `course_view` event (a lightweight "opened the course" ping).
- **`event="finish"` may issue a certificate and unlock later tasks.** It is not a
  bookkeeping call. Only send it when the learner genuinely completed the task; never send
  it to "tidy up" a record or to unblock navigation.

Then:

```
edusoho_me_course_progress(course_id)   → taskCount, taskResultCount, progress %, nextTask, deadline
```

## Enrolment

```
edusoho_course_get(course_id)   → read `access` and `isFree` BEFORE trying
edusoho_course_enroll(course_id)
```

`access` explains why joining may be refused (full, closed, paid, expired). A **paid** course
cannot be joined this way — it needs the purchase flow, which the **edusoho-commerce** skill
covers.

Enrolment acts as **the account this connection is bound to**, not the person you are
chatting with. Check `edusoho_system_capabilities` → `identity` and say whose account you are
about to enrol. If they wanted themselves enrolled, an administrator may need to issue them
their own token.

`edusoho_course_unenroll` is **destructive**: on some schools it triggers a refund and
forfeits recorded progress, and re-joining a paid course means paying again. Confirm with a
human first.

## Rosters and cohorts

```
edusoho_course_member_list(target_type="course", target_id=…, role="student", limit=…)
```

Each member record carries `learnedNum`, `isLearned`, `finishedTime`, `deadline` and
`lastLearnTime` — enough to answer "who has finished" and "who has gone quiet" without
per-learner calls. `target_type="course_set"` gives recent joiners of the product instead.

## Classrooms

A classroom (班级) bundles several courses into a programme with its own price and expiry
policy. Joining a classroom is **not** the same as joining each of its courses.

```
edusoho_classroom_get(classroom_id)        → expiryMode / expiryValue explain how long access lasts
edusoho_classroom_courses(classroom_id)    → the course_id values inside it
```

## Item-bank exercises

Practice banks (题库练习), on EduSoho 21.1.4+. `chapterEnable` and `assessmentEnable` say
which practice modes exist; `edusoho_exercise_modules` lists them, each typed `chapter`
(practice by section) or `assessment` (mock exam). On older schools these answer
`api_not_found` — explain the version gap rather than retrying.

## Certificates

```
edusoho_certificate_search()          → what this school issues
edusoho_certificate_get(certificate_id)
```

`isObtained` says whether the bound account already holds it; `autoIssue` says whether
finishing the course grants it automatically; `expiryDay` is its validity in days. Needs
EduSoho 21.1.4+.

## Honesty about partial data

Composites report failed sections under `partial`; lists report `truncated` and `has_more`.
When either is set, say what you could not retrieve. A learner told "you have 3 courses left"
from a truncated list is worse served than one told "here are 3 of them — there are more".
