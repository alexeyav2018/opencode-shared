## MODIFIED Requirements

### Requirement: Определение субагента analyst
Проект SHALL содержать файл `.opencode/agents/analyst.md` с определением project-local субагента `analyst` в формате markdown.

#### Scenario: Структура файла analyst.md
- **WHEN** OpenCode загружает `.opencode/agents/analyst.md`
- **THEN** файл содержит frontmatter с полями: `description`, `mode: subagent`, `permission` (edit: allow, bash: allow, question: allow, serena_*: deny, serena_find_*: allow, serena_get_*: allow, serena_search_*: allow, serena_list_dir: allow, serena_read_memory: allow, serena_write_memory: allow, serena_edit_memory: allow), и системный промпт с инструкциями аналитика

### Requirement: Работа аналитика с Memory Bank
Субагент analyst SHALL использовать Serena memory `analyst/notes` для сохранения и восстановления контекста аналитической работы.

#### Scenario: Чтение контекста при старте
- **WHEN** analyst начинает работу
- **THEN** он MUST вызвать `serena_read_memory` с именем `analyst/notes` и дополнительно использовать только тот контекст, который явно передан в задаче (push-модель)

#### Scenario: Сохранение решений
- **WHEN** analyst завершает фазу (explore, propose или archive)
- **THEN** он MUST сохранить значимые решения и контекст в Serena memory `analyst/notes`

#### Scenario: Изоляция записи
- **WHEN** analyst вызывает `serena_write_memory` или `serena_edit_memory`
- **THEN** параметр `memory_name` MUST быть равен `analyst/notes`

### Requirement: Permission model — deny-by-default для Serena
Субагент analyst SHALL использовать deny-by-default permission model для всех Serena tools с явным allow для read/navigation tools и memory tools.

#### Scenario: Read tools разрешены
- **WHEN** analyst вызывает любой из инструментов: `serena_find_symbol`, `serena_find_file`, `serena_find_referencing_symbols`, `serena_get_symbols_overview`, `serena_search_for_pattern`, `serena_list_dir`
- **THEN** вызов разрешён (permission: allow)

#### Scenario: Memory tools разрешены
- **WHEN** analyst вызывает любой из инструментов: `serena_read_memory`, `serena_write_memory`, `serena_edit_memory`
- **THEN** вызов разрешён (permission: allow)

#### Scenario: Write tools заблокированы
- **WHEN** analyst вызывает любой из инструментов: `serena_replace_symbol_body`, `serena_insert_after_symbol`, `serena_insert_before_symbol`, `serena_rename_symbol`, `serena_safe_delete_symbol`, `serena_replace_content`
- **THEN** вызов заблокирован (permission: deny)

#### Scenario: Memory listing tools заблокированы
- **WHEN** analyst вызывает любой из инструментов: `serena_list_memories`, `serena_delete_memory`, `serena_rename_memory`
- **THEN** вызов заблокирован (permission: deny)

#### Scenario: Onboarding tools заблокированы
- **WHEN** analyst вызывает любой из инструментов: `serena_check_onboarding_performed`, `serena_onboarding`, `serena_initial_instructions`
- **THEN** вызов заблокирован (permission: deny)

### Requirement: Промпт-запрет на Serena memory tools
Промпт analyst.md SHALL содержать явное указание файла памяти `analyst/notes` и запрет на использование любых других memory-имён.

#### Scenario: Промпт содержит имя файла и запрет
- **WHEN** OpenCode загружает `.opencode/agents/analyst.md`
- **THEN** системный промпт содержит секцию, указывающую что файл памяти — `analyst/notes`, и запрещающую читать/писать другие memory-имена
