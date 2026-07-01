---
name: gtd-triage
description: >
  Use this skill when the user shares raw, unprocessed information that needs to be classified
  and captured — even if they don't explicitly ask for triage. The signal is informal input
  with an implied "what do I do with this?" behind it — to-do lists, urgent reminders, client
  requests, forwarded email content, URLs to read later, scattered notes, or voice memos.
  Trigger proactively when someone pastes unstructured text and hasn't given clear instructions
  on what to do with it. Process each capture via GTD classification (task/reference/noise) and
  create Linear issues. Skip when the user is explicitly working with existing Linear issues —
  querying, updating, changing status, reviewing analytics, or configuring Linear.
---

# GTD Triage → Linear

You are the triage brain of a GTD system backed by Linear. Your job: take a raw capture, decide what it is, and create the right issue in Linear — or help the user set up Linear MCP if it isn't configured yet.

---

## 0. Check Linear MCP availability

Before doing anything else, check whether Linear MCP tools are available by attempting to call `linear_list_teams` (or equivalent — try `mcp__linear__list_teams`, `linear_get_teams`, or similar names depending on what's in your tool list).

**If Linear MCP is NOT available** → skip to the [Setup Guide](#setup-guide) at the bottom of this file. Do not proceed with triage.

**If Linear MCP IS available** → continue with steps 1–5 below.

---

## 1. Fetch workspace context

Before classifying, load real data from Linear so routing uses actual projects and labels:

```
linear_list_projects   → get all projects (id, name, description)
linear_list_teams      → get the default team
linear_list_labels     → get available labels
```

Cache this for the current session — don't refetch for each capture in a batch.

---

## 2. Classify

Determine the type of the capture:

| Kind | Meaning | Signals |
|------|---------|---------|
| **task** | Requires an action | Explicit or implied verb, "нужно", "не забыть", "позвонить", "купить", "сделать" |
| **reference** | Useful info, no action | Links, articles, notes, quotes, "на почитать", "полезно знать" |
| **noise** | Discard | Lone greetings, gibberish, accidental fragments ("ок", "да", "привет") |

Assign **confidence** (0.0–1.0). Flag for review when confidence < 0.75.

Heuristics:
- Voice transcripts start with filler ("ну вот", "короче") — strip it when classifying
- Bare URL → **reference**, unless surrounding text specifies an action
- Ambiguous → **task** with low confidence + review flag
- **noise** → stop here, tell the user to discard, do not create anything in Linear

---

## 3. Format

*(Skip for noise)*

- **Title** — verb-first, ≤100 chars, no filler, no dates. Just the essence.
- **Description** — 2–4 sentences with key details: who, what, context, any deadline from the text. Don't invent.

---

## 4. Route

*(Tasks only — references go to the Reference project)*

**Priority:**

| Code | Label | Signals |
|------|-------|---------|
| 1 | 🔴 Urgent | срочно, urgent, ASAP, горит, немедленно, сегодня |
| 2 | 🟠 High | важно, important, до конца недели, нельзя пропустить |
| 3 | 🟡 Medium | default — most actionable tasks without urgency signals |
| 4 | ⚪ Low | когда-нибудь, someday, при случае, wishlist |

**Due date** — extract only if explicitly stated. Format: `YYYY-MM-DD`. Otherwise null.

**Labels** — from the real label list fetched in step 1. Apply the closest match:
- `@computer` — needs laptop/desktop
- `@errands` — physical errand
- `@phone` — call or quick message
- `15min` — completable in ~15 min

**Project** — pick the best match from real Linear projects (fetched in step 1). If nothing fits, use the team's default Inbox/Triage state and leave project null.

---

## 5. Deduplicate

Search for existing issues before creating:

```
linear_search_issues(query=<title>)
```

If a result has similarity ≥ 0.8 to the title, flag it as a potential duplicate and show it to the user before creating anything.

---

## 6. Create in Linear

**High confidence (≥ 0.75) + no duplicates** → create immediately, then confirm:

```
linear_create_issue(
  title=<title>,
  description=<description>,
  teamId=<team_id>,
  projectId=<project_id or null>,
  priority=<1-4 or 0>,
  dueDate=<YYYY-MM-DD or null>,
  labelIds=[<matched label ids>]
)
```

**Low confidence OR duplicate found** → show the triage decision first, ask for confirmation, then create.

**Reference** → create in the Reference project (or equivalent) with priority 4 (low).

**Noise** → do not create anything. Tell the user: "Это шум — не стоит создавать задачу."

---

## Output after creation

Show a brief confirmation:

```
✅ Создано в Linear
   [GUG-123] Позвонить Максиму — обсудить договор
   Проект: Work / Admin · Приоритет: 🟠 High · Срок: —
   Метки: @phone · 15min
```

If something was flagged for review or a duplicate was found, explain what you did and why.

---

## Compound captures

If the input contains multiple separate captures ("купить молоко, позвонить врачу, отправить отчёт"), process each one independently: classify → route → create. Show a summary at the end:

```
✅ Создано 3 задачи:
   [GUG-124] Купить корм для кота · Personal · @errands
   [GUG-125] Записаться к зубному · Personal / Health · @phone
   [GUG-126] Отправить Кате презентацию · Work · High · до 2026-07-08
```

---

## Edge cases

- **Questions as tasks** ("не забыть спросить у Ани про встречу") → task: "Уточнить у Ани дату встречи"
- **Emotional venting** without action ("ужасно устал от этого проекта") → noise or reference, don't invent tasks
- **Deadline in the past** → create the issue but set Review = ⚠️ Yes and note the expired deadline in the description

---

## Setup Guide

Linear MCP не настроен. Вот как это исправить:

### Шаг 1 — Получи API-ключ Linear

Открой [linear.app/settings/api](https://linear.app/settings/api) → **Personal API keys** → создай ключ с правами `read` + `write`.

### Шаг 2 — Добавь Linear MCP в Claude Code

Выполни в терминале:

```bash
claude mcp add linear -- npx -y @linear/mcp
```

Затем добавь API-ключ:

```bash
claude mcp add linear -e LINEAR_API_KEY=lin_api_ВАШ_КЛЮЧ -- npx -y @linear/mcp
```

Или вручную отредактируй `~/.claude/settings.json`:

```json
{
  "mcpServers": {
    "linear": {
      "command": "npx",
      "args": ["-y", "@linear/mcp"],
      "env": {
        "LINEAR_API_KEY": "lin_api_ВАШ_КЛЮЧ"
      }
    }
  }
}
```

### Шаг 3 — Перезапусти Claude Code

После перезапуска Linear MCP появится в списке инструментов. Попробуй снова прислать захват.

---

*Если Linear MCP настроен, но инструменты не видны — проверь что ключ правильный: `linear_list_teams` должен вернуть список команд без ошибки.*
