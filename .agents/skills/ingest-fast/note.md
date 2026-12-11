# Class note

The note is what I read instead of the slides and the recording, and the base I memorize from in quiz and retell. It explains how the subject works and why, in a few connected ideas; it is not a transcript digest.

## Selection

Before drafting prose, filter the class against `Фокус` in `<slug>-course.md`: keep only what a student of this course should be able to explain on the exam or test, and push everything else into `Пропущено` right away.

- Keep:
	- definitions and distinctions between close terms in the teacher's words, mechanisms, and trade-offs with their reasons;
	- teacher's positions (especially against common practice) and rules for real work with their reasons;
	- lists the student must know as a set (e.g. 12 factors, adding from talk only what slides lack) - apply `Фокус` to incidental slide enumerations like any other detail;
	- subject-core commands, configs, and APIs as code blocks.
- Keep in one line or code only: a number/example only when the mechanism or formula is unclear without it ("changes cause 70%+ of failures"); a story's technical lesson (skip organizational or discipline anecdotes once the technical failure mode is stated); a proof/derivation's core idea; general basics only if the rest builds on them; chat Q&A only if it adds a definition or rule; a linked article only where the teacher pointed; demo/live-coding only as code with outcome comments (one line if it only illustrates an already stated idea). Label reconstructed spoken code right before its block with a citation; add your own code only when the idea lacks a source example, labeled `(вне конспекта) Пример кода` right before its block.
- Drop into `> [!note]- Пропущено`: setup/tool trivia (logins, click paths, editor plugins/settings, format syntax trivia, style conventions like "2 spaces" or "lowercase filenames", demo helper packages), tangential stories, repeated recaps, and homework details (`ДЗ`). Teacher hints on what matters for the exam go to "Акценты преподавателей" in the course file.
- Omit silently what sources don't cover (no "не обсуждали" rows). Apply `AGENTS.md` `(вне конспекта)` / `"по лектору"` only to facts kept in the note; check questionable or surprising behavioral claims against official docs when docs/network access is available.

## Structure

- First list 3-6 main ideas of the class as thesis claims with their reason (not topic labels); sections follow those ideas, not slide order or talk chronology.
- Put each retained fact in the section whose idea it explains; anything that fits none goes to `Пропущено`, not into a catch-all section ("Основы", "Правила", "Разное").
- Define each term on its first use. Merge updates into an existing note instead of appending duplicates.
- End with a collapsed callout naming what was cut, grouping details from the same demo or digression under one short label:
  ```markdown
  > [!note]- Пропущено
  > байка про инцидент X, демо настройки панели Y, ДЗ.
  ```

## Form

- Choose the tightest layout that makes the relationship visible (e.g. a table for multi-attribute comparisons with one distinct question per column, a numbered list for steps/timelines, a code block with short comments for commands/configs/queries/logs/right-wrong code, or another form when it conveys the structure more clearly); never use prose tables for code variants.
- Give each paragraph one question to answer (1-2 short sentences without packed parenthetical examples); move an unrelated question to its own short paragraph, and use a table or code block when comparing variants or showing commands, queries, or formulas.
- Use bullet or numbered lists only for real enumerations, steps, or parallel items under one point; leave unrelated standalone facts as short paragraphs instead of bullets. Keep each bullet to one short clause with one fact, split facts joined by `;` into separate bullets, group sub-points with tab-indented child bullets, and group or trim lists longer than ~8 items by the ideas they serve.
- Term definitions: `**Термин** - одна фраза` on its own line; bold only terms being defined (not causes, problems, or positions).
- Russian cheat-sheet prose: cut filler, lead-ins ("Ниже...", "X различаются тем, что..."), and officialese ("является", "осуществляется", "обеспечивает", "в рамках"). Every line needs a real subject and verb (no arrows or lone bold words in place of verbs), starts its own sentence after headings, and fixes obvious transcript typos silently (`[?]` only when meaning is in doubt).
- Wikilinks to concepts covered in active subjects (follow an existing link into `_archive/`, or search `_archive/` only when the request covers archived material).
- Citations (for timestamped recordings): place one at the end of each section's opening paragraph or intro sentence and on each definition; place a timestamp immediately after any claim, list/table item, or sentence drawn from a different moment (including mid-paragraph), instead of stacking multiple timestamps at the end of a paragraph or leaving bare timestamp lines under tables.
- Before saving, verify kept facts accurately reflect the sources (no invented causes in paraphrases) and obey the formatting rules above.

## Examples (illustrative)

Code-centered section (thesis -> code -> numbered rules -> trade-off):

````markdown
## Дедлок

**Дедлок** - вечная взаимная блокировка потоков, при которой программа зависает. Разбудить такие потоки снаружи нельзя, поможет только перезапуск программы. ([00:24](https://kontur.ktalk.ru/recordings/ApfZoVY7uNlZXrUh9YzR?t=24))

Классический пример - вложенные блокировки в разном порядке: ([04:45](https://kontur.ktalk.ru/recordings/ApfZoVY7uNlZXrUh9YzR?t=285))

```csharp
// поток 1: Петя -> Вася
lock (petya)
{
    Thread.Sleep(100);   // даём второму потоку взять свой лок
    lock (vasya) { ... }
}

// поток 2: Вася -> Петя
lock (vasya)
{
    Thread.Sleep(100);
    lock (petya) { ... }
}
// поток 1 держит Петю и ждёт Васю, поток 2 держит Васю и ждёт Петю
```

"Молитва против дедлоков" работает в любых языках: ([32:10](https://kontur.ktalk.ru/recordings/ApfZoVY7uNlZXrUh9YzR?t=1930))
1. Вложенные блокировки везде брать в одном порядке.
	- порядок задаёт неизменный ключ: ID или имя, но не баланс
2. Отпускать блокировки в обратном порядке, как стек.
	- `lock` делает это сам, следить надо при ручных `Mutex` и `Monitor`

Один глобальный лок на все переводы убирает дедлоки, но пропускает только один перевод за раз и не подходит при высокой нагрузке. ([11:43](https://kontur.ktalk.ru/recordings/ApfZoVY7uNlZXrUh9YzR?t=703))
````

Overview/comparison section (thesis -> compact table -> cut list):

```markdown
## Ключ шардирования выбирают по частым запросам

Ключ определяет, какие данные лежат на одном шарде: удачный выбор держит частую выборку на одном узле, а неудачный рассылает запросы по всему кластеру. ([25:52](https://tbank.ktalk.ru/recordings/dQWo5vMh2QqvqjgNbN4N?t=1552))

| Способ назначения      | Что упрощает                     | Где проблема                         |
| ---------------------- | -------------------------------- | ------------------------------------ |
| Диапазон ID            | Соседние ID читаются вместе      | Новые записи бьют в последний шард   |
| Хеш ID                 | Равномерная запись по узлам      | Запрос диапазона обходит все шарды   |
| Принадлежность клиенту | Вся история клиента в одном узле | Крупный клиент перегружает свой шард |

> [!note]- Пропущено
> Повторение прошлой лекции, история о падении поисковика, оргвопросы по экзамену.
```
