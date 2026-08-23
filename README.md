# Offer Merge plugin for Claude Code

Talk to [Offer Merge](https://offermerge.com) — an active-recall study platform for technical
interview prep — from inside Claude Code. Ask it to pull your progress, browse the public
catalog, build a konspekt for an upcoming interview, or add cards, quizzes, and code tasks to
your own themes.

## Install

```
/plugin marketplace add reganomika/offermerge-plugin
/plugin install offermerge@offermerge
```

## What happens next

Claude Code connects to the Offer Merge MCP server. The first tool call opens your browser for
OAuth sign-in — no token to copy or paste. After that, just ask in plain language: "show my
progress in the iOS track", "add three Go interview cards to my backend-basics theme", "build me
a konspekt for a Python interview next week".

## What's inside

- **Skill** (`use-offermerge`) — teaches Claude Code the product's data model (direction → theme →
  card/quiz/task, konspekts as personal collections) and the exact behavior of each tool,
  including the one that fully replaces a konspekt's layout instead of merging into it.
- **MCP server** — remote HTTP server at `api.offermerge.com/mcp`, 14 tools split cleanly into
  read-only lookups and draft-only writes. Nothing publishes content or deletes anything; both
  stay manual actions on the site.

More at [offermerge.com](https://offermerge.com).

---

## Offer Merge plugin для Claude Code

Работа с [Offer Merge](https://offermerge.com) — платформой подготовки к техническим
собеседованиям на активном припоминании — прямо из Claude Code. Прогресс, публичный каталог,
сборка конспекта под собеседование, билеты/тесты/код-задачи в своих темах — всё словами, без
переключения на сайт.

### Установка

```
/plugin marketplace add reganomika/offermerge-plugin
/plugin install offermerge@offermerge
```

### Что дальше

Claude Code подключается к MCP-серверу Offer Merge. При первом вызове инструмента откроется
браузер для входа через OAuth — вставлять токен вручную не нужно. Дальше просто просите: «покажи
мой прогресс по iOS», «добавь три билета про Go в тему backend-basics», «собери конспект под
питон-собес на следующей неделе».

### Что внутри

- **Скилл** (`use-offermerge`) — модель данных продукта (направление → тема → билет/тест/задача,
  конспект как личная подборка) и точное поведение каждого инструмента, включая тот, что
  полностью заменяет раскладку конспекта, а не дополняет её.
- **MCP-сервер** — удалённый HTTP-сервер на `api.offermerge.com/mcp`, 14 инструментов, честно
  разделённых на чтение и запись только черновиков. Ничего не публикует и не удаляет — оба
  действия остаются ручными на сайте.

Подробнее — [offermerge.com](https://offermerge.com).
