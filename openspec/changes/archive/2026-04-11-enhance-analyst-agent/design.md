## Context

Субагент analyst определён в `.opencode/agents/analyst.md` и работает в двух фазах: Understand (исследование) и Formalize (создание артефактов). Текущее состояние:

- **Permissions**: только `edit: allow`, `bash: allow` — все остальные tools получают fallback `ask`
- **Serena доступ**: промпт упоминает 3 из 6 read-tools, write/memory tools не заблокированы явно
- **Интерактивность**: переход между фазами через текстовое предложение ("Shall I proceed?"), нет structured questions
- **Question tool**: не упомянут в permissions, fallback = `ask`

Связанные файлы:
- `.opencode/agents/analyst.md` — определение субагента
- `AGENTS.md` — правила использования MCP серверов (инструкция main agent)
- `opencode.json` — конфигурация MCP серверов (agents там не определяются)

## Goals / Non-Goals

**Goals:**
- Обеспечить analyst'у явный read-only доступ к Serena code navigation tools
- Полностью заблокировать Serena write и memory tools (deny-by-default + промпт)
- Дать analyst'у возможность задавать structured questions через `question` tool
- Ввести обязательные checkpoint'ы (hard stop) между фазами через `question` tool
- Расширить промпт-инструкции по Serena до полного списка read tools

**Non-Goals:**
- Изменение developer субагента
- Изменение конфигурации MCP серверов в `opencode.json`
- Изменение logic фаз (содержимого Understand / Formalize)
- Добавление новых фаз

## Decisions

### Decision 1: Deny-by-default для Serena (Approach B)

**Выбор**: Заблокировать все Serena tools одним правилом `serena_*: deny`, затем открыть конкретные read tools через allow-правила.

**Альтернатива**: Deny only specific write/memory tools (Approach A) — 5 deny-правил для конкретных инструментов.

**Обоснование**: Approach B безопаснее — новые Serena write tools автоматически блокируются. Approach A требует ручного добавления deny-правила для каждого нового write tool.

### Decision 2: Permission rules — порядок и паттерны

Правила в frontmatter `analyst.md` (last matching rule wins):

```yaml
permission:
  edit: allow
  bash: allow
  question: allow
  serena_*: deny
  serena_find_*: allow
  serena_get_*: allow
  serena_search_*: allow
  serena_list_dir: allow
```

**Обоснование паттернов:**
- `serena_find_*` покрывает: `find_symbol`, `find_file`, `find_referencing_symbols` — все read-only, нет write tools с этим префиксом
- `serena_get_*` покрывает: `get_symbols_overview` — единственный `get_*` tool
- `serena_search_*` покрывает: `search_for_pattern` — единственный `search_*` tool
- `serena_list_dir` — конкретный tool, без wildcard, потому что `serena_list_*` поймал бы `serena_list_memories`

**Заблокировано автоматически через `serena_*: deny`:**
- Write tools: `replace_symbol_body`, `insert_after_symbol`, `insert_before_symbol`, `rename_symbol`, `safe_delete_symbol`, `replace_content`
- Memory tools: `list_memories`, `read_memory`, `write_memory`, `edit_memory`, `delete_memory`, `rename_memory`
- Onboarding tools: `check_onboarding_performed`, `onboarding`, `initial_instructions`

### Decision 3: Belt-and-suspenders запрет memory tools

**Выбор**: Помимо permission deny, добавить явный запрет в промпте analyst.md на использование Serena memory tools.

**Обоснование**: Permission — это hard enforcement (OpenCode не даст вызвать). Промпт — soft reminder, чтобы модель даже не пыталась, экономя token'ы на отклонённые вызовы.

### Decision 4: Checkpoint'ы через question tool

**Выбор**: Обязательный вызов `question` tool с предустановленными опциями на русском языке после каждой фазы.

**Альтернатива**: Текстовые вопросы (текущий подход) — модель может проигнорировать или пользователь пропустить.

**Обоснование**: `question` tool создаёт настоящий hard stop — модель не может продолжить без ответа пользователя. Опции на русском для единообразия с остальной документацией.

### Decision 5: Onboarding tools — deny

**Выбор**: Не открывать `check_onboarding_performed`, `onboarding`, `initial_instructions` для analyst.

**Обоснование**: Onboarding — протокол main agent'а. Analyst получает весь необходимый контекст через task prompt (push-модель).

## Risks / Trade-offs

**[Новый Serena read tool будет автоматически заблокирован]** → При обновлении Serena проверить, не появились ли новые read tools, и добавить их в allow-список.

**[`serena_list_dir` без wildcard]** → Единственное конкретное правило. Если Serena переименует tool, правило перестанет работать. Маловероятно, но стоит помнить.

**[Question tool в ACP mode]** → В ACP mode `question` tool требует `OPENCODE_ENABLE_QUESTION_TOOL=1`. Наш проект использует стандартный TUI mode, но стоит задокументировать это ограничение.
