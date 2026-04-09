# Спецификация конфигурации MCP серверов

## Requirements

### Requirement: Конфигурационный файл MCP серверов
Проект SHALL содержать файл `opencode.json` в корне репозитория, определяющий все MCP серверы для OpenCode. Файл MUST соответствовать JSON-схеме `https://opencode.ai/config.json`.

#### Scenario: Валидная структура opencode.json
- **WHEN** файл `opencode.json` загружается OpenCode
- **THEN** он содержит поле `$schema` со значением `https://opencode.ai/config.json`, поле `instructions` (массив путей к файлам инструкций) и поле `mcp` (объект с определениями серверов)

### Requirement: Определение сервера Serena
Конфигурация SHALL содержать определение MCP сервера `serena` типа `local`, запускаемого через `uvx` с пакетом из репозитория `git+https://github.com/oraios/serena`. Сервер MUST запускаться с параметрами `--context ide` и `--project-from-cwd`.

#### Scenario: Запуск Serena через uvx
- **WHEN** OpenCode инициализирует MCP сервер `serena`
- **THEN** выполняется команда `uvx --from git+https://github.com/oraios/serena serena start-mcp-server --context ide --project-from-cwd`

#### Scenario: Тип подключения Serena
- **WHEN** определение сервера `serena` загружается из `opencode.json`
- **THEN** поле `type` имеет значение `local`

### Requirement: Определение сервера Context7
Конфигурация SHALL содержать определение MCP сервера `context7` типа `remote` с URL `https://mcp.context7.com/mcp`. Сервер MUST поддерживать опциональный API-ключ через переменную окружения `CONTEXT7_API_KEY`.

#### Scenario: Подключение к Context7 без API-ключа
- **WHEN** переменная окружения `CONTEXT7_API_KEY` не установлена
- **THEN** сервер `context7` подключается к `https://mcp.context7.com/mcp` с ограниченными лимитами запросов

#### Scenario: Подключение к Context7 с API-ключом
- **WHEN** переменная окружения `CONTEXT7_API_KEY` установлена
- **THEN** сервер `context7` передаёт её значение в заголовке `CONTEXT7_API_KEY` для увеличения лимитов

### Requirement: Определение сервера Memory Bank
Конфигурация SHALL содержать определение MCP сервера `memory-bank` типа `local`, запускаемого через `npx -y @movibe/memory-bank-mcp`. Сервер MUST запускаться в режиме `code` с папкой `memory-bank/default`. Дополнительно SHALL быть определены серверы `memory-bank-analyst` с папкой `memory-bank/analyst` и `memory-bank-developer` с папкой `memory-bank/developer`.

#### Scenario: Запуск Memory Bank (default)
- **WHEN** OpenCode инициализирует MCP сервер `memory-bank`
- **THEN** выполняется команда `npx -y @movibe/memory-bank-mcp --mode code --folder memory-bank/default`

#### Scenario: Изоляция пространства имён по умолчанию
- **WHEN** основной агент использует Memory Bank
- **THEN** данные сохраняются в директорию `memory-bank/default/` относительно корня проекта

#### Scenario: Запуск Memory Bank (analyst)
- **WHEN** OpenCode инициализирует MCP сервер `memory-bank-analyst`
- **THEN** выполняется команда `npx -y @movibe/memory-bank-mcp --mode code --folder memory-bank/analyst`

#### Scenario: Запуск Memory Bank (developer)
- **WHEN** OpenCode инициализирует MCP сервер `memory-bank-developer`
- **THEN** выполняется команда `npx -y @movibe/memory-bank-mcp --mode code --folder memory-bank/developer`

#### Scenario: Изоляция пространств analyst и developer
- **WHEN** субагент `analyst` использует MCP сервер `memory-bank-analyst`
- **THEN** данные сохраняются в директорию `memory-bank/analyst/` относительно корня проекта

### Requirement: Ссылки на файлы инструкций
Конфигурация SHALL содержать поле `instructions` с массивом путей к файлам инструкций, которые загружаются OpenCode как системные промпты для AI-агента.

#### Scenario: Загрузка AGENTS.md как инструкций
- **WHEN** OpenCode читает поле `instructions` из `opencode.json`
- **THEN** массив содержит путь `AGENTS.md`, и этот файл существует в корне репозитория
