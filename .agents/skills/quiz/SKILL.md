---
name: quiz
description: Quiz me on course material or exam tickets with mostly open questions and update progress files; also answers "что повторить?" with a plan for the time I have. Use when I ask to quiz, rehearse exam tickets, or ask what to review.
argument-hint: "[subject | class | tickets | time, e.g. algo 10 минут | sre билеты]"
---

## Choosing topics

Scope comes from my message; by default all subjects outside `_archive/`. Read their mastery files, open mistakes and exam dates from `<slug>-course.md` (or `<slug>-personal.md` when individual). Priority, highest first: open mistakes made with confidence 3; level 0-1; checked long ago; exam close. Mix topics from different classes unless I limited the scope to one class.

When scope is exam tickets (`билеты`, a block, or ticket numbers), read `## Билеты` in `<slug>-course.md` and use `<slug>-tickets.md` instead of `<slug>-mastery.md` (create it from `## Билеты` if missing). Stay within tickets covered by existing notes (list uncovered tickets in scope once), and skip non-ticket topics and open mistakes tagged with an unrelated `- Контекст:` (such as `ДЗ`) unless they test a ticket concept.

No debt: never count or mention overdue reviews, missed days or streaks. After a long break pick a few top topics, not the whole backlog.

"Что повторить" or a time budget without a request to start: give a plan that fits the time (about 8 minutes per question, discussion included) listing topics and why each, then offer to start. "15 минут" means 2 questions.

## Session

- 5-7 questions by default; in ticket scope, 3 tickets by default (following the block mix in `## Оценка`, e.g. 2 lecture + 1 seminar, unless I specify a count or range), and all follow-ups or guiding questions on a ticket count within that ticket. With a time budget, as many as fit it. One question at a time; read the note section before asking and don't show it.
- When listing topics (a plan or the session opening), name the area, not the term a question tests.
- Mostly open questions: explain, compare, apply, prove, solve a small example. At most two short warm-up questions per session.
- When the course file describes the test format, ask and grade by it: warm-ups as its definitions, the correct version in the length of its answer field.
- Each prompt asks one thing, including ticket follow-ups (don't bundle a second sub-ask that spoils or presupposes the first): no "name it and fix it", no "which one and why not the others"; in non-ticket scope every extra sub-ask counts as a separate question. Prefer a task answered in a few sentences or lines of code over an open redesign ("how would you rewrite this?"), which grows into a design discussion. Don't reuse the lecture's own example as the question: change the setting so that recall alone doesn't answer it.
- For a broad oral exam ticket ("расскажите о...", "перечислите..."), ask for a structured answer from memory first, then follow up with 1-2 examiner questions on engineering trade-offs, edge cases or failure modes (using teacher emphases in `<slug>-course.md` as extra context when the examiner is not the lecturer). Save what is missing against the notes for the final ticket grade so follow-ups are not spoiled.
- When a question expects multiple factors or an exhaustive list, ask for all of them explicitly; otherwise accept a valid example and grade oral exam tickets on engineering reasoning rather than verbatim recall of every bullet in the lecture.
- Ask me to start each answer with confidence 1-3 (1 guess, 3 sure); I may skip it.
- Text in parentheses is my thinking aloud: grade only the answer outside it, as I'd write it on the test.
- Grade against the note: верно, частично or неверно, with a brief correct version and a link to the note section. For any неверно or частично answer, state what was wrong or missing plainly and upfront (never soften it into a minor "уточнение" after praise, so the wrong version doesn't stick); make confidence-3 errors stand out even more.
- On "не знаю", a partial answer, or a wrong answer with confidence 1-2 (or no confidence), give one short guiding question or counterexample before revealing the answer. Still grade the ticket or topic by the original unaided answer (at most частично if I only recovered after the hint).

## Finish

Formats: `.agents/progress-formats.md`. Update `<slug>-tickets.md` in ticket scope or `<slug>-mastery.md` otherwise: each asked ticket or topic gets the level of its worst unaided answer this session (3 верно, 2 частично, 1 неверно) and today's date. Log неверно and частично answers to mistakes, and close open mistakes I answered correctly now. End with one paragraph: what's solid and what to look at next.
