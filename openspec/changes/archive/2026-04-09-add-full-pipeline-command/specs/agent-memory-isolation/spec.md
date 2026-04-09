# Спецификация изоляции памяти агентов

## ADDED Requirements

### Requirement: Три пространства Memory Bank
Проект SHALL определять три изолированных пространства Memory Bank: `default` (общий контекст), `analyst` (контекст аналитика), `developer` (контекст разработчика).

#### Scenario: Файловая структура Memory Bank
- **WHEN** все три MCP сервера Memory Bank инициализированы
- **THEN** создаются директории `memory-bank/default/`, `memory-bank/analyst/`, `memory-bank/developer/`

### Requirement: Общее пространство default
Пространство `memory-bank/default/` SHALL содержать общий контекст проекта, доступный для чтения всем агентам.

#### Scenario: Чтение default всеми агентами
- **WHEN** любой агент (analyst или developer) начинает работу
- **THEN** он MUST прочитать `memory-bank/default/` для получения общего контекста проекта

### Requirement: Пространство analyst
Пространство `memory-bank/analyst/` SHALL содержать контекст специфичный для аналитической работы: паттерны спецификаций, решения по спецификациям, карту capabilities.

#### Scenario: Содержимое пространства analyst
- **WHEN** analyst сохраняет контекст в `memory-bank/analyst/`
- **THEN** он сохраняет: решения по спецификациям, паттерны формулировки requirements, карту существующих capabilities и их связей

### Requirement: Пространство developer
Пространство `memory-bank/developer/` SHALL содержать контекст специфичный для разработки: стандарты кодирования, архитектурные паттерны, тестовые конвенции, команды build/test.

#### Scenario: Содержимое пространства developer
- **WHEN** developer сохраняет контекст в `memory-bank/developer/`
- **THEN** он сохраняет: команды build и test, выявленные стандарты кодирования, архитектурные паттерны проекта, тестовые конвенции

### Requirement: Изоляция записи
Каждый агент SHALL записывать данные только в своё пространство Memory Bank.

#### Scenario: Analyst не пишет в developer
- **WHEN** analyst записывает данные в Memory Bank
- **THEN** он использует MCP сервер `memory-bank-analyst` и данные сохраняются ТОЛЬКО в `memory-bank/analyst/`

#### Scenario: Developer не пишет в analyst
- **WHEN** developer записывает данные в Memory Bank
- **THEN** он использует MCP сервер `memory-bank-developer` и данные сохраняются ТОЛЬКО в `memory-bank/developer/`
