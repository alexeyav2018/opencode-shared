# Спецификация конфигурации MCP серверов (delta)

## MODIFIED Requirements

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
