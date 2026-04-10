# Спецификация прямой архивации в pipeline

## Overview

`direct-archive-orchestration` — архивация выполняется `openspec-full-pipeline` напрямую, без вызова analyst subagent. Это механическая операция: mv директории, diff спецификаций, подтверждение пользователя.

## Requirements

### Requirement: Pipeline выполняет архивацию сам

После успешного завершения этапа apply + verify, pipeline выполняет архивацию без привлечения analyst.

#### Scenario: Выполнение архивации
- **WHEN** developer этап (apply + verify) завершается успешно
- **THEN** pipeline выполняет:
  1. `openspec status --change "{name}" --json` — проверка completion статуса
  2. Проверка и отображение warnings если есть incomplete artifacts/tasks
  3. Проверка delta specs в `openspec/changes/{name}/specs/`
  4. Если delta specs существуют — показать summary diff и запросить подтверждение (sync/skip)
  5. `mkdir -p openspec/changes/archive`
  6. `mv openspec/changes/{name} openspec/changes/archive/YYYY-MM-DD-{name}`
  7. Отображение финального отчёта об архивации

### Requirement: Проверка completion перед архивацией

Pipeline проверяет статусы артефактов и задач, предупреждает пользователя о неполных.

#### Scenario: Предупреждение о неполных артефактах
- **WHEN** `openspec status` показывает incomplete artifacts
- **THEN** pipeline отображает warning: список неготовых артефактов
- **AND** запрашивает подтверждение пользователя перед продолжением

### Requirement: Delta specs handling

Pipeline проверяет наличие delta specs и предоставляет пользователю выбор.

#### Scenario: Delta specs существуют
- **WHEN** в `openspec/changes/{name}/specs/` есть файлы
- **THEN** pipeline показывает summary diff (что добавится/изменится/удастся в main specs)
- **AND** предлагает выбор: "Sync now" или "Archive without syncing"

### Requirement: Финальный отчёт

По завершении архивации pipeline отображает краткий отчёт.

#### Scenario: Финальный отчёт
- **WHEN** архивация выполнена
- **THEN** pipeline отображает:
  - Change name
  - Archive location: `openspec/changes/archive/YYYY-MM-DD-{name}/`
  - Статус delta specs: synced / skipped
  - Warning о любых неполных артефактах/задачах если были
