# Спецификация OpenSpec workflow

## Requirements

### Requirement: Конфигурация OpenSpec
Проект SHALL содержать файл `openspec/config.yaml` с полем `schema: spec-driven`, определяющим схему Spec-Driven Development.

#### Scenario: Инициализация OpenSpec
- **WHEN** команда `openspec init` выполняется в корне проекта
- **THEN** создаётся директория `openspec/` с файлом `config.yaml` (schema: spec-driven), директориями `specs/` и `changes/` (с вложенной `archive/`)

### Requirement: Жизненный цикл изменений
OpenSpec workflow SHALL поддерживать полный жизненный цикл изменений через 4 фазы: explore (исследование) -> propose (предложение) -> apply (реализация) -> archive (архивирование). Дополнительно SHALL быть доступна мета-фаза `full`, оркестрирующая все 4 фазы через единую команду с использованием специализированных субагентов.

#### Scenario: Последовательность фаз
- **WHEN** разработчик начинает работу над новой функциональностью
- **THEN** он MUST пройти фазы в порядке: explore (опционально) -> propose (обязательно) -> apply (обязательно) -> archive (обязательно)

#### Scenario: Полный автоматический pipeline
- **WHEN** разработчик запускает `/opsx-full`
- **THEN** оркестратор последовательно проводит все 4 фазы через специализированных субагентов: analyst (explore + propose) → developer (apply) → analyst (archive)

### Requirement: Команда explore
Команда `/opsx-explore` SHALL активировать режим исследования — мыслительный партнёр для изучения идей, анализа проблем и уточнения требований. В этом режиме MUST NOT создаваться файлы кода.

#### Scenario: Исследование перед предложением
- **WHEN** пользователь запускает `/opsx-explore`
- **THEN** AI-агент входит в режим диалога для обсуждения идей, может создавать диаграммы и заметки, но НЕ пишет код реализации

#### Scenario: Запрет на изменение кода в режиме explore
- **WHEN** AI-агент находится в режиме explore
- **THEN** он MUST NOT модифицировать исходный код проекта

### Requirement: Команда propose
Команда `/opsx-propose` SHALL создавать новое изменение со всеми артефактами: proposal.md (что и зачем), design.md (как), specs/ (спецификации требований), tasks.md (шаги реализации).

#### Scenario: Создание полного набора артефактов
- **WHEN** пользователь запускает `/opsx-propose` с описанием изменения
- **THEN** создаётся директория `openspec/changes/<name>/` со всеми артефактами в порядке зависимостей: proposal -> design + specs -> tasks

#### Scenario: Зависимости между артефактами
- **WHEN** создаются артефакты для нового изменения
- **THEN** proposal.md создаётся первым, design.md и specs/ создаются после proposal, tasks.md создаётся после design и specs

### Requirement: Команда apply
Команда `/opsx-apply` SHALL реализовывать задачи из tasks.md существующего изменения, отслеживая прогресс и отмечая выполненные задачи.

#### Scenario: Реализация задач по порядку
- **WHEN** пользователь запускает `/opsx-apply`
- **THEN** AI-агент читает tasks.md, находит первую невыполненную задачу и начинает её реализацию

#### Scenario: Отслеживание прогресса
- **WHEN** AI-агент завершает задачу из tasks.md
- **THEN** задача отмечается как выполненная (checkbox `[x]`) и агент переходит к следующей

### Requirement: Команда archive
Команда `/opsx-archive` SHALL архивировать завершённое изменение, перенося delta-спецификации в основные спецификации `openspec/specs/`.

#### Scenario: Архивирование изменения
- **WHEN** пользователь запускает `/opsx-archive` для завершённого изменения
- **THEN** delta-спецификации из `openspec/changes/<name>/specs/` мёржатся в `openspec/specs/`, а изменение перемещается в `openspec/changes/archive/`

#### Scenario: Sync спецификаций при архивировании
- **WHEN** изменение содержит ADDED требования в delta-спецификациях
- **THEN** эти требования добавляются в основные файлы `openspec/specs/<capability>/spec.md`

### Requirement: Команда full
Команда `/opsx-full` SHALL активировать полный pipeline доработки через единую точку входа, оркестрируя фазы explore, propose, apply и archive через специализированных субагентов analyst и developer.

#### Scenario: Полный цикл через одну команду
- **WHEN** пользователь запускает `/opsx-full "описание задачи"`
- **THEN** последовательно активируются: (1) analyst для интерактивного explore + propose, (2) developer для автономного apply с verify-циклом, (3) analyst для archive

### Requirement: Slash-команды OpenCode
Каждая фаза workflow SHALL быть доступна как slash-команда OpenCode, определённая в `.opencode/command/opsx-<phase>.md`.

#### Scenario: Доступность команд
- **WHEN** пользователь открывает проект в OpenCode
- **THEN** доступны 5 команд: `/opsx-explore`, `/opsx-propose`, `/opsx-apply`, `/opsx-archive`, `/opsx-full`

### Requirement: Slash-команда и skill для фазы full
Фаза full SHALL быть доступна как slash-команда `.opencode/command/opsx-full.md` и как skill `.opencode/skills/openspec-full-pipeline/SKILL.md`.

#### Scenario: Доступность команды full
- **WHEN** пользователь открывает проект в OpenCode
- **THEN** доступны 5 команд: `/opsx-explore`, `/opsx-propose`, `/opsx-apply`, `/opsx-archive`, `/opsx-full`

### Requirement: Skill-определения
Каждая фаза workflow SHALL также быть доступна как skill в `.opencode/skills/openspec-<phase>/SKILL.md` для автоматического вызова AI-агентом при совпадении контекста.

#### Scenario: Автоматическая активация skill
- **WHEN** AI-агент распознаёт задачу, соответствующую одному из skill (explore, propose, apply, archive)
- **THEN** он автоматически загружает соответствующий SKILL.md с инструкциями

### Requirement: Структура артефактов change
Каждое изменение SHALL содержать файл `.openspec.yaml` и набор артефактов, определяемых схемой `spec-driven`.

#### Scenario: Минимальная структура изменения
- **WHEN** создаётся новое изменение через `openspec new change "<name>"`
- **THEN** создаётся директория `openspec/changes/<name>/` с файлом `.openspec.yaml`
