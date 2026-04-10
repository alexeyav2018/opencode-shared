# Спецификация субагента-аналитика

## Purpose

Спецификация определяет субагента-аналитика для интерактивного исследования кодовой базы, создания артефактов OpenSpec и архивирования завершённых changes. Субагент обеспечивает read-only доступ к коду через Serena tools, использует Memory Bank для персистентного контекста и поддерживает обязательные checkpoint'ы между фазами через question tool.
## Requirements
### Requirement: Определение субагента analyst
Проект SHALL содержать файл `.opencode/agents/analyst.md` с определением project-local субагента `analyst` в формате markdown.

#### Scenario: Структура файла analyst.md
- **WHEN** OpenCode загружает `.opencode/agents/analyst.md`
- **THEN** файл содержит frontmatter с полями: `description`, `mode: subagent`, `permission` (edit: allow, bash: allow, question: allow, serena_*: deny, serena_find_*: allow, serena_get_*: allow, serena_search_*: allow, serena_list_dir: allow, serena_read_memory: allow, serena_write_memory: allow, serena_edit_memory: allow), и системный промпт с инструкциями аналитика

### Requirement: Роль аналитика -- explore
Субагент analyst SHALL поддерживать интерактивный режим explore: исследование кодовой базы, диалог с пользователем, уточнение требований.

#### Scenario: Интерактивный explore
- **WHEN** analyst запускается с фазой explore
- **THEN** он исследует кодовую базу, задаёт уточняющие вопросы пользователю (в том числе через `question` tool для structured questions), использует Serena read tools (`find_symbol`, `find_file`, `find_referencing_symbols`, `get_symbols_overview`, `search_for_pattern`, `list_dir`) для навигации по коду, и проверяет Memory Bank аналитика на наличие сохранённого контекста

#### Scenario: Предложение перехода к propose
- **WHEN** analyst считает, что понимание задачи достигнуто
- **THEN** он MUST вызвать `question` tool с checkpoint-опциями и ждать ответа пользователя перед переходом к следующей фазе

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

### Requirement: Поддержка question tool
Субагент analyst SHALL иметь явное разрешение на использование `question` tool для задания структурированных вопросов пользователю.

#### Scenario: Permission на question tool
- **WHEN** OpenCode загружает permissions analyst
- **THEN** permission для `question` tool установлен в `allow`

#### Scenario: Использование structured questions
- **WHEN** analyst хочет задать вопрос с ограниченным набором вариантов ответа
- **THEN** он MUST использовать `question` tool с предустановленными опциями на русском языке

### Requirement: Обязательные checkpoint'ы между фазами
Субагент analyst SHALL выполнять обязательный checkpoint через `question` tool после завершения каждой фазы (Understand, Formalize).

#### Scenario: Checkpoint после Understand
- **WHEN** analyst завершает фазу Understand
- **THEN** он MUST вызвать `question` tool с опциями: «Перейти к Formalize (Рекомендуется)», «Продолжить исследование», «Остановиться, у меня достаточно информации»
- **AND** он MUST NOT продолжать работу до получения ответа пользователя

#### Scenario: Checkpoint после Formalize
- **WHEN** analyst завершает фазу Formalize и создаёт артефакты
- **THEN** он MUST вызвать `question` tool с опциями: «Всё хорошо, завершить (Рекомендуется)», «Есть замечания, нужна доработка»
- **AND** он MUST NOT завершать работу до получения ответа пользователя

#### Scenario: Итерация после feedback
- **WHEN** пользователь выбирает «Есть замечания, нужна доработка» на checkpoint'е Formalize
- **THEN** analyst MUST запросить детали замечаний, внести изменения в артефакты, и снова вызвать checkpoint

