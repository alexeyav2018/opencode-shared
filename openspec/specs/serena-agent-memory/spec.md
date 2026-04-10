# serena-agent-memory Specification

## Purpose
TBD - created by archiving change remove-memory-bank. Update Purpose after archive.
## Requirements
### Requirement: Файл памяти агента analyst
Serena memory с именем `analyst/notes` SHALL использоваться субагентом analyst для персистентного хранения контекста аналитической работы.

#### Scenario: Чтение памяти при старте analyst
- **WHEN** analyst начинает работу
- **THEN** он MUST вызвать `serena_read_memory` с именем `analyst/notes` для восстановления контекста

#### Scenario: Запись памяти при завершении фазы analyst
- **WHEN** analyst завершает фазу (explore, propose или archive)
- **THEN** он MUST вызвать `serena_write_memory` или `serena_edit_memory` с именем `analyst/notes` для сохранения значимого контекста

#### Scenario: Analyst пишет только в свой файл
- **WHEN** analyst вызывает `serena_write_memory` или `serena_edit_memory`
- **THEN** параметр `memory_name` MUST быть равен `analyst/notes`

### Requirement: Файл памяти агента developer
Serena memory с именем `developer/notes` SHALL использоваться субагентом developer для персистентного хранения контекста разработки.

#### Scenario: Чтение памяти при старте developer
- **WHEN** developer начинает работу
- **THEN** он MUST вызвать `serena_read_memory` с именем `developer/notes` для восстановления контекста

#### Scenario: Запись памяти при завершении сессии developer
- **WHEN** developer завершает реализацию (Step 7: Report Results)
- **THEN** он MUST вызвать `serena_write_memory` или `serena_edit_memory` с именем `developer/notes` для сохранения контекста

#### Scenario: Developer пишет только в свой файл
- **WHEN** developer вызывает `serena_write_memory` или `serena_edit_memory`
- **THEN** параметр `memory_name` MUST быть равен `developer/notes`

### Requirement: Свободная структура содержимого
Содержимое файла памяти агента SHALL иметь свободную структуру в формате markdown. Агент сам определяет секции и организацию контента.

#### Scenario: Analyst организует свои заметки
- **WHEN** analyst записывает контекст в `analyst/notes`
- **THEN** он использует markdown-секции для организации (решения, паттерны, capabilities, предпочтения пользователя) по своему усмотрению

#### Scenario: Developer организует свои заметки
- **WHEN** developer записывает контекст в `developer/notes`
- **THEN** он использует markdown-секции для организации (команды build/test, стандарты кода, паттерны, gotchas) по своему усмотрению

### Requirement: Блокировка serena_list_memories для агентов
`serena_list_memories` SHALL быть заблокирован через YAML permissions для обоих субагентов (analyst и developer).

#### Scenario: Analyst не может листить memories
- **WHEN** analyst пытается вызвать `serena_list_memories`
- **THEN** вызов заблокирован на уровне OpenCode permissions (deny)

#### Scenario: Developer не может листить memories
- **WHEN** developer пытается вызвать `serena_list_memories`
- **THEN** вызов заблокирован на уровне OpenCode permissions (deny)

### Requirement: Промпт-ограничение на имя файла памяти
Промпт каждого агента SHALL содержать явное указание имени его файла памяти и запрет на использование любых других имён.

#### Scenario: Промпт analyst содержит имя файла
- **WHEN** OpenCode загружает `.opencode/agents/analyst.md`
- **THEN** системный промпт содержит явное указание: файл памяти — `analyst/notes`, запрещено читать/писать другие memory-имена

#### Scenario: Промпт developer содержит имя файла
- **WHEN** OpenCode загружает `.opencode/agents/developer.md`
- **THEN** системный промпт содержит явное указание: файл памяти — `developer/notes`, запрещено читать/писать другие memory-имена

