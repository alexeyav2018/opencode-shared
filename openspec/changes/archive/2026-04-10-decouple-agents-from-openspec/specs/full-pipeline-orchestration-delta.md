# Delta-спецификация: full-pipeline-orchestration

## Changes from Original

### Requirement: Skill openspec-full-pipeline — ИЗМЕНЁН

**Старое поведение**: Step 3 запускает `Task(analyst)` для архивации.

**Новое поведение**: Step 3 выполняется pipeline напрямую, без вызова analyst subagent.

#### Scenario: Архивация выполняется pipeline напрямую
- **WHEN** этап developer (apply + verify) завершается успешно
- **THEN** pipeline выполняет шаги архивации сам:
  1. `openspec status --change "{name}" --json` — проверка completion
  2. Проверка delta specs, запрос подтверждения если есть изменения
  3. `mkdir -p openspec/changes/archive && mv openspec/changes/{name} openspec/changes/archive/YYYY-MM-DD-{name}`
  4. Отображение финального отчёта

### Requirement: Инжектирование OpenSpec-навыков — ДОБАВЛЕНО

**Старое поведение**: Prompt для analyst содержит "activate openspec-propose", для developer — "activate openspec-apply".

**Новое поведение**: Pipeline явно указывает в prompt какие навыки загрузить и какие файлы создавать.

#### Scenario: Prompt для Explore этапа
- **WHEN** pipeline запускает Step 1 (Explore + Propose)
- **THEN** prompt для analyst содержит:
  - Указание загрузить навык `openspec-explore` для этапа Explore
  - После подтверждения пользователя — указание загрузить навык `openspec-propose` для этапа Propose
  - Разъяснение что файлы в `openspec/` — разрешённые

#### Scenario: Prompt для Apply этапа
- **WHEN** pipeline запускает Step 2 (Apply + Verify)
- **THEN** prompt для developer содержит: указание загрузить `openspec-apply-change` для change `{name}`, инструкцию реализовать все задачи
