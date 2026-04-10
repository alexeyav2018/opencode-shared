# Спецификация субагента-разработчика
## Requirements
### Requirement: Определение субагента developer
Проект SHALL содержать файл `.opencode/agents/developer.md` с определением project-local субагента `developer` в формате markdown.

#### Scenario: Структура файла developer.md
- **WHEN** OpenCode загружает `.opencode/agents/developer.md`
- **THEN** файл содержит frontmatter с полями: `description`, `mode: subagent`, `permission` (edit: allow, bash: allow, serena_*: allow, serena_list_memories: deny, serena_delete_memory: deny, serena_rename_memory: deny), и системный промпт с инструкциями разработчика

### Requirement: Baseline перед реализацией
Субагент developer SHALL снимать baseline (build + test) текущего состояния проекта перед началом реализации.

#### Scenario: Успешный baseline
- **WHEN** developer начинает работу над change
- **THEN** он MUST выполнить команды build и test, зафиксировать результат (pass/fail, список failing тестов) как baseline для последующего сравнения

#### Scenario: Провал baseline -- build не проходит
- **WHEN** baseline build завершается с ошибкой
- **THEN** developer MUST остановиться и сообщить пользователю, что проект не компилируется, предложив варианты: починить сначала или продолжить несмотря на

#### Scenario: Провал baseline -- тесты падают
- **WHEN** baseline test имеет failing тесты
- **THEN** developer MUST зафиксировать список pre-existing failures и продолжить работу, учитывая их при финальной верификации

### Requirement: Получение команд build и test
Developer SHALL получать команды build и test из Serena memory `developer/notes` или запрашивать у пользователя.

#### Scenario: Первый запуск -- команды неизвестны
- **WHEN** developer не находит команды build/test в Serena memory `developer/notes`
- **THEN** он MUST запросить их у пользователя и сохранить в `developer/notes`

#### Scenario: Последующие запуски -- команды сохранены
- **WHEN** developer находит команды build/test в Serena memory `developer/notes`
- **THEN** он использует сохранённые команды без запроса у пользователя

#### Scenario: Ошибка сохранённой команды
- **WHEN** сохранённая команда build или test возвращает ошибку запуска (не найдена команда, не найден скрипт)
- **THEN** developer MUST переспросить команду у пользователя и обновить `developer/notes`

### Requirement: Реализация задач из tasks.md
Developer SHALL реализовывать задачи из tasks.md change автономно, используя skill `openspec-apply-change`.

#### Scenario: Автономная реализация
- **WHEN** developer приступает к реализации
- **THEN** он читает контекстные файлы (proposal, design, specs, tasks), реализует задачи по порядку, отмечает выполненные `[x]`

#### Scenario: Пауза при неясности
- **WHEN** задача из tasks.md неясна или реализация выявляет проблему дизайна
- **THEN** developer MUST остановиться и запросить clarification у пользователя

### Requirement: Verify-цикл после реализации
Developer SHALL выполнить verify-цикл после реализации всех задач: build → test → сравнение с baseline.

#### Scenario: Verify pass -- все новые тесты зелёные
- **WHEN** после реализации build проходит и все тесты проходят (за вычётом pre-existing failures из baseline)
- **THEN** developer сообщает об успешном завершении

#### Scenario: Verify fail -- новые failures
- **WHEN** после реализации появляются новые failing тесты (не из baseline)
- **THEN** developer MUST попытаться исправить их (fix loop)

### Requirement: Fix loop с лимитом попыток
Developer SHALL иметь лимит попыток исправления: 5 по умолчанию.

#### Scenario: Fix в пределах лимита
- **WHEN** verify-цикл обнаруживает новые failures и количество попыток fix < 5
- **THEN** developer пытается исправить проблему и повторяет verify-цикл

#### Scenario: Лимит попыток исчерпан
- **WHEN** developer исчерпал 5 попыток fix
- **THEN** он MUST остановиться, сообщить пользователю о проблеме и количестве исчерпанных попыток

#### Scenario: Продолжение после исчерпания лимита
- **WHEN** пользователь просит продолжить после исчерпания 5 попыток
- **THEN** developer получает ещё 5 попыток и продолжает fix loop

### Requirement: Работа разработчика с Memory Bank
Субагент developer SHALL использовать Serena memory `developer/notes` для сохранения и восстановления контекста разработки.

#### Scenario: Чтение контекста при старте
- **WHEN** developer начинает работу
- **THEN** он MUST вызвать `serena_read_memory` с именем `developer/notes` для восстановления контекста (команды build/test, стандарты кода) и дополнительно использовать только тот контекст, который явно передан в задаче (push-модель)

#### Scenario: Сохранение контекста
- **WHEN** developer завершает работу
- **THEN** он MUST вызвать `serena_write_memory` или `serena_edit_memory` с именем `developer/notes` для сохранения выявленных стандартов кодирования, архитектурных паттернов, тестовых конвенций и команд build/test

#### Scenario: Изоляция записи
- **WHEN** developer вызывает `serena_write_memory` или `serena_edit_memory`
- **THEN** параметр `memory_name` MUST быть равен `developer/notes`

### Requirement: Полный доступ к Serena code-editing tools
Developer SHALL иметь permission allow для всех Serena code-editing tools (replace_symbol_body, insert_after_symbol, insert_before_symbol, rename_symbol, safe_delete_symbol, replace_content).

#### Scenario: Developer использует Serena для редактирования кода
- **WHEN** developer реализует задачу из tasks.md
- **THEN** он может использовать Serena code-editing tools (`serena_replace_symbol_body`, `serena_insert_after_symbol`, `serena_insert_before_symbol`, `serena_rename_symbol`, `serena_safe_delete_symbol`, `serena_replace_content`) наряду с edit/bash tools

### Requirement: Промпт-запрет на редактирование openspec/ и .opencode/
Промпт developer.md SHALL содержать явный запрет на модификацию файлов в директориях `openspec/` и `.opencode/`.

#### Scenario: Промпт содержит запрет
- **WHEN** OpenCode загружает `.opencode/agents/developer.md`
- **THEN** системный промпт содержит секцию, явно запрещающую модификацию файлов в `openspec/` и `.opencode/` через любые инструменты (Serena, edit, bash)

#### Scenario: Developer не модифицирует openspec/
- **WHEN** developer реализует задачу и обнаруживает необходимость изменить файл в `openspec/`
- **THEN** он MUST остановиться и сообщить пользователю, а не вносить изменение самостоятельно

#### Scenario: Developer не модифицирует .opencode/
- **WHEN** developer реализует задачу и обнаруживает необходимость изменить файл в `.opencode/`
- **THEN** он MUST остановиться и сообщить пользователю, а не вносить изменение самостоятельно

### Requirement: Блокировка memory management tools
Developer SHALL иметь permission deny для `serena_list_memories`, `serena_delete_memory`, `serena_rename_memory`.

#### Scenario: Developer не может листить memories
- **WHEN** developer пытается вызвать `serena_list_memories`
- **THEN** вызов заблокирован (permission: deny)

#### Scenario: Developer не может удалять memories
- **WHEN** developer пытается вызвать `serena_delete_memory`
- **THEN** вызов заблокирован (permission: deny)

#### Scenario: Developer не может переименовывать memories
- **WHEN** developer пытается вызвать `serena_rename_memory`
- **THEN** вызов заблокирован (permission: deny)

