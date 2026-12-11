---
name: ingest-fast
description: Quickly turn class materials (files in _inbox/, paths, pasted text, links) into compact notes, many classes in one run, without questions. Use for the backlog of accumulated lectures or when I ask for a fast ingest.
argument-hint: "[subject, class type and numbers, files]"
---

Work without asking me anything: mark unresolved doubts as `[?]` in the note and give their count in the final report. Ask only when material fits no existing subject (for its name, slug and semester).

1. Inputs: what my message names (including pasted text and links), else pending materials in `_inbox/`. Treat `_inbox/inbox.md` as an entry queue and leave it in place.
2. Match each input to a subject (from my message, else by content against the `<slug>-course.md` files) and to a class: type and number from my message or the material, else the next free number. Materials of one class go into one note.
3. New subject: create `subjects/s<N>-<slug>/` with `<slug>-course.md` from the template below, filling only what I told you, and in `_private/subjects/s<N>-<slug>/` a mastery file with just the table header and an empty mistakes file.
4. Put each input into the subject's `raw/` using the class's real identifier (`L03`, `P10`, `HW2`, or topic if unnumbered) as `<slug>-<class>-<kind>.<ext>` (`transcript`, `slides`, `handout`, `text`, etc.):
	- move files from `_inbox/` (except `_inbox/inbox.md`), copy files from elsewhere; reuse an identical file already in `raw/`, and give distinct files of the same kind distinct names;
	- pasted text, transcripts and other plain text get `.md`, so citations to them open in Obsidian;
	- non-video URLs (online slides, articles): fetch readable text into `raw/<slug>-<class>-<kind>.md` when accessible (leave untouched if blocked or dynamic SPA), and put all input URLs into the note's `links`; don't try to fetch videos;
	- a Толк recording (`https://<host>.ktalk.ru/recordings/<id>`) without a transcript among the inputs: download it with `curl -fsS 'https://<host>.ktalk.ru/api/recordings/<id>/transcript/file?type=Text'` (no login needed) via a temp file and save to `raw/<slug>-<class>-transcript.md` only if valid readable text is returned; on failure use other class sources or leave the class in inbox if none remain.
5. Process classes one at a time: read the class's sources in full (chunk long PDFs if your file-reading tool caps pages per call), write its note, then move to the next.
6. Write the note in `notes/` under the `AGENTS.md` naming pattern with frontmatter `ingest: fast` by `note.md` in this folder; read it before the first note.
7. A class that had a note before, even one I deleted to redo: keep its file name unless the topic changed; whenever filename or headings change, fix incoming wikilinks in Markdown notes, course files, tickets and progress files (excluding `raw/` and `.git`).
	- A note I deleted to redo is written from the sources only: don't read the old version, git history included.
8. Ensure `Фокус` in `<slug>-course.md` is filled (replace a missing or placeholder line with `[?]` and report it) and update it when the class shows the course teaches more or something else. Keep it one sentence.
9. Add the class's topics to mastery (format: `.agents/progress-formats.md`): 2-5 per class, each narrow enough for one quiz question set, level 0, checked `-`. When updating existing rows, keep levels and dates for unchanged or renamed topics, and set level 0 with `-` for genuinely new ones.
10. Re-read `_inbox/inbox.md` if it exists right before editing it in place, and remove only entries completed in this run: I add entries during the session.
11. Final report in chat: one line per class (file and number of `[?]`), then guesses you made about subject, number or date, unfetched non-video URLs, and a changed course focus.

## Course file template

Sections in this order; leave out a section until there is something to put in it. Teachers are a table; emphases are bullets grouped under `###` per teacher when there are several. `Фокус` is one sentence on what the course teaches to understand.

```markdown
---
exam:
---
# <Название курса>

Фокус: <чему учит курс>

## Преподаватели

| Кто | Что ведёт | Где работает |
| --- | --------- | ------------ |

## Расписание
## Оценка
## План курса
## Акценты преподавателей
## Ссылки

## Билеты    # omit empty sections, including this one, until populated
```
