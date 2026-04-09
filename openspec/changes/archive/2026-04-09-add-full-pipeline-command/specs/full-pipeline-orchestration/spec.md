# Спецификация оркестрации полного pipeline

## ADDED Requirements

### Requirement: Slash-команда /opsx-full
Проект SHALL содержать slash-команду `/opsx-full` в файле `.opencode/command/opsx-full.md`, которая активирует полный цикл доработки через единую точку входа.

#### Scenario: Запуск полного pipeline
- **WHEN** пользователь выполняет `/opsx-full "описание задачи"`
- **THEN** активируется skill `openspec-full-pipeline`, который последовательно оркестрирует три этапа: analyst (explore + propose) → developer (apply + verify) → analyst (archive)

#### Scenario: Запуск без описания задачи
- **WHEN** пользователь выполняет `/opsx-full` без аргументов
- **THEN** оркестратор MUST запросить описание задачи у пользователя через AskUserQuestion

### Requirement: Skill openspec-full-pipeline
Проект SHALL содержать skill `openspec-full-pipeline` в `.opencode/skills/openspec-full-pipeline/SKILL.md`, определяющий логику оркестрации трёх этапов pipeline.

#### Scenario: Последовательность этапов
- **WHEN** skill `openspec-full-pipeline` активируется
- **THEN** он последовательно запускает: (1) Task(analyst) для explore + propose, (2) Task(developer) для apply + verify, (3) Task(analyst) для archive

#### Scenario: Передача контекста между этапами
- **WHEN** этап analyst (explore + propose) завершается
- **THEN** оркестратор передаёт developer-у имя change, а developer получает контекст из артефактов OpenSpec на диске (proposal.md, design.md, specs/, tasks.md)

#### Scenario: Обработка ошибки на этапе
- **WHEN** любой этап pipeline завершается с ошибкой или субагент сообщает о блокировке
- **THEN** оркестратор MUST остановить pipeline и сообщить пользователю о проблеме, предложив варианты продолжения

### Requirement: Промежуточный отчёт между этапами
Оркестратор SHALL отображать краткий промежуточный отчёт между этапами pipeline.

#### Scenario: Переход от analyst к developer
- **WHEN** analyst завершает этап explore + propose
- **THEN** оркестратор отображает: имя change, список созданных артефактов, сообщение о переходе к этапу реализации

#### Scenario: Переход от developer к archive
- **WHEN** developer завершает этап apply + verify
- **THEN** оркестратор отображает: прогресс задач, результат build и test, сообщение о переходе к архивированию

### Requirement: Финальный отчёт pipeline
По завершении всех этапов оркестратор SHALL отображать финальный сводный отчёт.

#### Scenario: Успешное завершение pipeline
- **WHEN** все три этапа pipeline завершились успешно
- **THEN** оркестратор отображает: имя change, список этапов со статусами, путь к архиву, общее время выполнения (опционально)
