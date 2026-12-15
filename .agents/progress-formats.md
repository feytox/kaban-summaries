# Progress files

`<slug>-mastery.md` is one table, a row per topic:

```markdown
| Тема | Заметка | Уровень | Проверено |
| --- | --- | --- | --- |
| Открытая адресация | [[algo-L03-хеш-таблицы]] | 0 | - |
```

Уровень: 0 не проверено, 1 не знаю, 2 частично, 3 знаю; Проверено is the date of the last check. Store only these facts: what to review is computed when asked.

`<slug>-tickets.md` tracks exam tickets separately when `<slug>-course.md` has a ticket list, using the same `Уровень` and `Проверено` semantics:

```markdown
| Билет | Тема                               | Уровень | Проверено |
| ----- | ---------------------------------- | ------- | --------- |
| 1.1   | Надёжность и что мы можем измерить | 0       | -         |
```

`Билет` matches `## Билеты` in `<slug>-course.md` (`1.1` for block 1 item 1, or `1` when there are no blocks). Ticket-scoped `quiz` and `cheatsheet` read and update `<slug>-tickets.md` instead of `<slug>-mastery.md`.

`<slug>-mistakes.md` is a log, newest entry first:

```markdown
### 2026-10-21 - Открытая адресация - [[algo-L03-хеш-таблицы]]
- Вопрос: ...
- Мой ответ (уверенность 3): ...
- Верно: ...
- Почему ошибся: ...
```

Confidence and cause are optional: if confidence was skipped, write `- Мой ответ: ...`; add `Почему ошибся` only when a reason was given or established. Add `- Контекст: ДЗ` (or another scope) for mistakes tied to a specific homework or project so ticket-scoped quiz and cheatsheet skip them.

When I later answer the same point correctly, add `- Закрыто: <date>` to the entry.
