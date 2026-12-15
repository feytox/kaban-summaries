---
name: cheatsheet
description: Write a review sheet for a subject, some of its classes, or its exam tickets from my progress files: the material itself, weakest topics first, so I revise without opening the notes. Use when I ask for a шпаргалка or a file with what to review.
argument-hint: "[subject and classes or tickets, where to save, e.g. mtap L06-L07 в корень vault | sre билеты]"
---

Read the notes in scope, their topics in mastery, the mistakes log (formats: `.agents/progress-formats.md`) and the test or exam format in the course file.

When scope is exam tickets (`билеты`, a block, or ticket numbers), read `## Билеты` in `<slug>-course.md` and use `<slug>-tickets.md` instead of `<slug>-mastery.md` when it exists. Include only material answering those tickets (weakest first, skipping non-ticket topics and mistakes tagged with an unrelated `- Контекст:` such as `ДЗ` unless they test a ticket concept), and list any tickets still lacking notes at the top.

The sheet is read instead of the notes: state the material in it and link a note section only for details. It covers what I still need, weakest first:
- open mistakes: the correct version and the trap that caught me
- topics at level 0-1, then level 2
- level 3: one line each, for a quick self-check

When the course file describes the test format, shape the sheet to it, e.g. definitions in the length of the answer field.

Write as in the Form section of `.agents/skills/ingest-fast/note.md` and keep the content rules of AGENTS.md (по лектору, вне конспекта). Keep length proportional to the mastery levels above, avoiding padding on level 3 topics.

Save it where I say as `<slug>-cheatsheet-<scope>.md` (scope like `L06-L07` or `tickets`), replacing an older sheet of the same scope there; ask if I didn't say where. Don't commit it: it is a snapshot that goes stale with the next quiz.
