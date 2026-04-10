# Спецификация субагента-аналитика

## Requirements

### Requirement: Определение субагента analyst
Проект SHALL содержать файл `.opencode/agents/analyst.md` с определением project-local субагента `analyst` в формате markdown.

#### Scenario: Структура файла analyst.md
- **WHEN** OpenCode загружает `.opencode/agents/analyst.md`
- **THEN** файл содержит frontmatter с полями: `description`, `mode: subagent`, `permission` (edit: deny, bash: allow), и системный промпт с инструкциями аналитика

#### Scenario: Видимость субагента
- **WHEN** пользователь вводит `@` в OpenCode
- **THEN** субагент `analyst` отображается в автокомплите для ручного вызова

### Requirement: Роль аналитика -- explore
Субагент analyst SHALL поддерживать интерактивный режим explore: исследование кодовой базы, диалог с пользователем, уточнение требований.

#### Scenario: Интерактивный explore
- **WHEN** analyst запускается с фазой explore
- **THEN** он исследует кодовую базу, задаёт уточняющие вопросы пользователю, использует Serena для навигации по коду, и проверяет Memory Bank аналитика на наличие сохранённого контекста

#### Scenario: Предложение перехода к propose
- **WHEN** analyst считает, что понимание задачи достигнуто
- **THEN** он MUST предложить пользователю перейти к фазе propose и ждать явного подтверждения

#### Scenario: Запрет на запись кода в режиме explore
- **WHEN** analyst находится в режиме explore
- **THEN** он MUST NOT модифицировать исходный код проекта (permission edit: deny)

### Requirement: Роль аналитика -- propose
Субагент analyst SHALL поддерживать интерактивный режим propose: создание артефактов OpenSpec (proposal, design, specs, tasks) с согласованием у пользователя.

#### Scenario: Создание артефактов
- **WHEN** analyst переходит к фазе propose после подтверждения пользователя
- **THEN** он активирует skill `openspec-propose` и создаёт все необходимые артефакты (proposal.md, design.md, specs/, tasks.md)

#### Scenario: Согласование артефактов с пользователем
- **WHEN** analyst создаёт артефакты
- **THEN** он MUST показать пользователю результат и учесть корректировки до завершения фазы

### Requirement: Роль аналитика -- archive
Субагент analyst SHALL поддерживать фазу archive: архивирование завершённого change, sync delta-спецификаций.

#### Scenario: Архивирование change
- **WHEN** analyst запускается с фазой archive
- **THEN** он активирует skill `openspec-archive-change` для архивирования и sync спецификаций

### Requirement: Работа аналитика с Memory Bank
Субагент analyst SHALL использовать Memory Bank для сохранения и восстановления контекста аналитической работы.

#### Scenario: Чтение контекста при старте
- **WHEN** analyst начинает работу
- **THEN** он MUST прочитать `memory-bank/analyst/` (свой ролевой контекст) и дополнительно использовать только тот контекст, который явно передан в задаче (push-модель)

#### Scenario: Сохранение решений
- **WHEN** analyst завершает фазу (explore, propose или archive)
- **THEN** он MUST сохранить значимые решения и контекст в `memory-bank/analyst/`

#### Scenario: Изоляция записи
- **WHEN** analyst записывает в Memory Bank
- **THEN** он MUST использовать только MCP сервер `memory-bank-analyst`, записывающий в `memory-bank/analyst/`
