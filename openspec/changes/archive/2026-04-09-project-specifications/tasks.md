## 1. Создание структуры директорий спецификаций

- [x] 1.1 Создать директорию `openspec/specs/mcp-servers-config/`
- [x] 1.2 Создать директорию `openspec/specs/agent-instructions/`
- [x] 1.3 Создать директорию `openspec/specs/openspec-workflow/`
- [x] 1.4 Создать директорию `openspec/specs/project-integration/`

## 2. Перенос спецификации MCP серверов

- [x] 2.1 Создать файл `openspec/specs/mcp-servers-config/spec.md` на основе delta-спецификации: требования к opencode.json, определения Serena, Context7, Memory Bank, ссылки на инструкции

## 3. Перенос спецификации инструкций агентов

- [x] 3.1 Создать файл `openspec/specs/agent-instructions/spec.md` на основе delta-спецификации: приоритеты инструментов, правила Serena/Context7/Memory Bank, стандартные workflow, анти-паттерны

## 4. Перенос спецификации OpenSpec workflow

- [x] 4.1 Создать файл `openspec/specs/openspec-workflow/spec.md` на основе delta-спецификации: конфигурация OpenSpec, жизненный цикл изменений, команды explore/propose/apply/archive, skill-определения

## 5. Перенос спецификации интеграции

- [x] 5.1 Создать файл `openspec/specs/project-integration/spec.md` на основе delta-спецификации: процедура копирования, зависимости, переменные окружения, онбординг OpenSpec, чек-лист

## 6. Обновление конфигурации OpenSpec

- [x] 6.1 Заполнить поле `context` в `openspec/config.yaml` описанием tech-stack проекта (OpenCode, MCP серверы, OpenSpec CLI, Bun/Node.js)

## 7. Валидация

- [x] 7.1 Проверить что все 4 спецификации созданы и содержат корректные требования с тестируемыми сценариями
- [x] 7.2 Выполнить `openspec status` и убедиться что нет ошибок
