# Спецификация субагента-разработчика

## Requirements

### Requirement: Определение субагента developer
Проект SHALL содержать файл `.opencode/agents/developer.md` с определением project-local субагента `developer` в формате markdown.

#### Scenario: Структура файла developer.md
- **WHEN** OpenCode загружает `.opencode/agents/developer.md`
- **THEN** файл содержит frontmatter с полями: `description`, `mode: subagent`, `permission` (edit: allow, bash: allow), и системный промпт с инструкциями разработчика

#### Scenario: Видимость субагента
- **WHEN** пользователь вводит `@` в OpenCode
- **THEN** субагент `developer` отображается в автокомплите для ручного вызова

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
Developer SHALL получать команды build и test из Memory Bank или запрашивать у пользователя.

#### Scenario: Первый запуск -- команды неизвестны
- **WHEN** developer не находит команды build/test в `memory-bank/developer/`
- **THEN** он MUST запросить их у пользователя и сохранить в `memory-bank/developer/`

#### Scenario: Последующие запуски -- команды сохранены
- **WHEN** developer находит команды build/test в `memory-bank/developer/`
- **THEN** он использует сохранённые команды без запроса у пользователя

#### Scenario: Ошибка сохранённой команды
- **WHEN** сохранённая команда build или test возвращает ошибку запуска (не найдена команда, не найден скрипт)
- **THEN** developer MUST переспросить команду у пользователя и обновить Memory Bank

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
Субагент developer SHALL использовать Memory Bank для сохранения и восстановления контекста разработки.

#### Scenario: Чтение контекста при старте
- **WHEN** developer начинает работу
- **THEN** он MUST прочитать `memory-bank/developer/` (свой ролевой контекст: команды build/test, стандарты кода) и дополнительно использовать только тот контекст, который явно передан в задаче (push-модель)

#### Scenario: Сохранение контекста
- **WHEN** developer завершает работу
- **THEN** он MUST сохранить в `memory-bank/developer/` выявленные стандарты кодирования, архитектурные паттерны, тестовые конвенции и команды build/test

#### Scenario: Изоляция записи
- **WHEN** developer записывает в Memory Bank
- **THEN** он MUST использовать только MCP сервер `memory-bank-developer`, записывающий в `memory-bank/developer/`
