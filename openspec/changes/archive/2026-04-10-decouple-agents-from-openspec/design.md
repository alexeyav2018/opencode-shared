## Context

Репозиторий `opencode-shared` — шаблонная конфигурация для OpenCode AI coding assistant. Содержит определения агентов (`analyst`, `developer`), навыков (skills), MCP-серверов и Memory Bank.

Текущая архитектура агентов и pipeline:

```
┌──────────────┐                 ┌─────────────────────┐
│   analyst   │────────────────▶│  openspec-propose   │
│             │────────────────▶│  openspec-archive    │
│ Explore →    │                 └─────────────────────┘
│ Propose →                              ▲
│ Archive        analyst жестко знает об OpenSpec
└──────────────┘

┌──────────────┐                 ┌─────────────────────┐
│  developer   │────────────────▶│  openspec-apply      │
└──────────────┘                 └─────────────────────┘

┌──────────────────────────┐
│ openspec-full-pipeline   │
│                          │
│ analyst(explore+propose) │
│ developer(apply+verify) │
│ analyst(archive) ←── лишнее звено для mv
└──────────────────────────┘
```

Целевая архитектура после изменений:

```
┌──────────────┐
│   analyst   │  Универсальный аналитик
│              │  - Understand (generic)
│ Understand → │  - Formalize (generic)
│ Formalize    │  Навыки загружает из prompt
└──────────────┘

┌──────────────┐
│  developer   │  Универсальный разработчик
│              │  - Step 4: задачи из prompt
│ Implement →  │    (inline/файл/навык)
│ Verify       │
└──────────────┘

┌──────────────────────────┐
│ openspec-full-pipeline   │
│                          │
│ Step 1: analyst +        │
│   openspec-explore →     │  ← Explore через навык
│   openspec-propose       │  ← Propose через навык
│                          │
│ Step 2: developer +      │
│   openspec-apply-change  │  ← Apply через навык
│                          │
│ Step 3: АРХИВАЦИЯ САМ   │  ← Без analyst
└──────────────────────────┘
```

**Проблема**: Агенты непригодны для задач вне OpenSpec. Нельзя просто сказать "исследуй код и напиши спецификацию" — агент ожидает OpenSpec workflow.

## Goals / Non-Goals

**Goals:**
- Агент `analyst` становится универсальным: Explore + Formalize без привязки к OpenSpec
- Агент `developer` получает задачи универсально (inline, файл, или через навык)
- `openspec-full-pipeline` инжектит OpenSpec-специфику в prompt агентов
- Pipeline выполняет архивацию напрямую (механика, не аналитика)

**Non-Goals:**
- Не менять OpenSpec-навыки (`openspec-propose`, `openspec-apply-change`, `openspec-archive-change`, `openspec-explore`)
- Не менять архитектуру MCP или Memory Bank
- Не менять `AGENTS.md` — это общие инструкции для агентов

## Decisions

### Decision 1: analyst — от `edit: deny` к `edit: allow` с ограничениями

**Выбор**: Сменить `permission.edit: deny` на `edit: allow`, но добавить явное ограничение в системном промпте.

**Обоснование**:
- Аналитик должен уметь создавать документы (спеки, планы) — для этого нужен write
- `edit: deny` был как guardrail против случайной модификации кода
- Замена на явное ограничение в промпте: "можно писать только файлы по указанию пользователя/оркестратора"

**Альтернативы**:
- Оставить `edit: deny`, создавать файлы через bash: неудобно, неконсистентно
- Полный `edit: allow`: слишком широко, analyst может случайно изменить код

### Decision 2: analyst — две generic фазы с активацией по задаче

**Выбор**: Understand (исследование) и Formalize (создание документов) — активируются по типу задачи.

**Обоснование**:
- Сохраняет полезную структуру: сначала понять, потом формализовать
- Не жесткая последовательность: задача определяет какие фазы нужны
- Переход Understand → Formalize требует подтверждения пользователя (хороший checkpoint)

**Фазовая активация**:

| Задача | Фазы |
|--------|------|
| "исследуй X" | Understand |
| "напиши спеку для Y" (контекст ясен) | Formalize |
| "разберись и составь план" | Understand → Formalize |

### Decision 3: developer Step 4 — источник задач из prompt

**Выбор**: Step 4 становится "получи задачи из prompt, реализуй". Задачи могут прийти:
- inline (перечислены в prompt)
- из файла (путь в prompt)
- через навык (если указан `openspec-apply-change`)

**Обоснование**:
- Сохраняет существующий flow для OpenSpec (через навык)
- Добавляет гибкость для не-OpenSpec задач
- Developer остаётся универсальным исполнителем

### Decision 4: pipeline делает архивацию сам

**Выбор**: Step 3 (архивация) выполняется pipeline напрямую, без вызова analyst.

**Обоснование**:
- Архивация — чистая механика: `mv` директории, diff спецификаций, confirm user
- Analyst для этого не нужен (у него read-only код, но bash есть)
- Pipeline уже имеет доступ к bash, может выполнить эти команды сам
- Убирает лишнее звено в цепочке

**Что делает pipeline при архивации**:
1. `openspec status --change "{name}" --json` — проверить completion
2. Показать warnings если incomplete
3. Delta specs diff (если есть)
4. `mkdir -p openspec/changes/archive && mv ...`
5. Финальный отчёт

### Decision 5: analyst не знает о навыках напрямую

**Выбор**: Агент не содержит списка известных навыков. Если в prompt указан навык — агент загружает и следует инструкциям.

**Обоснование**:
- Подход A из обсуждения: агент — чистый исполнитель, навыки подключаются через prompt
- Агент становится легче: не содержит хардкода про OpenSpec
- Pipeline (или пользователь) инжектит нужный контекст

## Risks / Trade-offs

| Риск | Митигация |
|------|-----------|
| Analyst с `edit: allow` случайно изменит код | Явное ограничение в prompt: "редактируй только файлы по указанию" |
| Developer не поймёт откуда брать задачи без подсказок | Чёткая инструкция в Step 4: задачи из prompt |
| Pipeline-архивация дублирует логику `openspec-archive-change` skill | Приемлемо: архивация — 5 bash-команд, не стоит subagent |
| Analyst теряет структуру без жёстких фаз | Сохранены две generic фазы с activation по задаче |
