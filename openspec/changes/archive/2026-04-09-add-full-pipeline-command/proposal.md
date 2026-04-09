## Why

Текущий OpenSpec workflow требует от пользователя ручного вызова четырёх отдельных команд (`/opsx-explore`, `/opsx-propose`, `/opsx-apply`, `/opsx-archive`) для полного цикла доработки. Это создаёт когнитивную нагрузку, требует знания порядка фаз и не обеспечивает специализации агентов по ролям (аналитик vs. разработчик). Необходима единая команда `/opsx-full`, которая оркестрирует весь pipeline через специализированных субагентов с изолированной долговременной памятью.

## What Changes

- Новая slash-команда `/opsx-full` -- точка входа в полный pipeline доработки
- Новый skill `openspec-full-pipeline` -- логика оркестрации трёх этапов
- Новый субагент `analyst` (project-local) -- специализированный агент-аналитик для explore, propose и archive
- Новый субагент `developer` (project-local) -- специализированный агент-разработчик для apply с verify-циклом (build + test)
- Два новых инстанса Memory Bank MCP сервера: `memory-bank-analyst` и `memory-bank-developer` с изолированными пространствами памяти
- Обновление `opencode.json` для регистрации новых MCP серверов

## Capabilities

### New Capabilities
- `full-pipeline-orchestration`: Оркестрация полного цикла доработки через единую команду `/opsx-full` с последовательным вызовом специализированных субагентов (analyst → developer → analyst)
- `analyst-agent`: Субагент-аналитик с предзагруженными инструкциями для explore (интерактивный), propose (интерактивный) и archive; read-only доступ к коду; изолированная память в `memory-bank/analyst/`
- `developer-agent`: Субагент-разработчик с предзагруженными инструкциями для apply с verify-циклом (baseline → implement → build → test → fix loop до 5 попыток); полный доступ к коду; изолированная память в `memory-bank/developer/`
- `agent-memory-isolation`: Изоляция долговременной памяти по ролям: `memory-bank/default/` (общий контекст, читается всеми), `memory-bank/analyst/` (специфика аналитика), `memory-bank/developer/` (специфика разработчика)

### Modified Capabilities
- `mcp-servers-config`: Добавление двух новых определений MCP серверов `memory-bank-analyst` и `memory-bank-developer` в opencode.json
- `openspec-workflow`: Добавление новой фазы `full` как мета-команды, оркестрирующей существующие фазы explore → propose → apply → archive

## Impact

- **Файлы конфигурации**: `opencode.json` (добавление MCP серверов), `.opencode/command/opsx-full.md` (новая команда), `.opencode/skills/openspec-full-pipeline/SKILL.md` (новый skill)
- **Агенты**: `.opencode/agents/analyst.md`, `.opencode/agents/developer.md` (новые project-local субагенты)
- **Memory Bank**: новые директории `memory-bank/analyst/` и `memory-bank/developer/`
- **Зависимости**: не добавляются новые внешние зависимости; используются существующие MCP серверы и OpenSpec CLI
- **Обратная совместимость**: существующие команды `/opsx-explore`, `/opsx-propose`, `/opsx-apply`, `/opsx-archive` продолжают работать без изменений
