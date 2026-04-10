# opencode-shared

Общие настройки OpenCode — MCP серверы и инструкции — переиспользуемые в нескольких проектах.

## Содержимое

```
opencode-shared/
  AGENTS.md                       ← правила использования MCP серверов (загружается через instructions)
  opencode.json                   ← определения MCP серверов + инструкции
  README.md
```

## Как это работает

OpenCode загружает конфигурацию из двух мест:

- **На уровне проекта**: `.opencode/`, `opencode.json` в корне проекта — специфичные переопределения для проекта

## Интеграция

### Вариант B: Скопировать opencode.json в ваш проект

Скопируйте все кроме README.md в корень вашего проекта и скорректируйте пути при необходимости. Это даёт полный контроль над MCP серверами для каждого проекта.

## MCP Серверы

`opencode.json` в этом репозитории определяет 3 MCP сервера:

| Сервер | Тип | Назначение |
|--------|------|-------------|
| `serena` | local (`uvx`) | Символьная навигация и редактирование кода (на базе LSP) |
| `context7` | remote | Актуальная документация библиотек и фреймворков |
| `memory-bank` | local (`npx`) | Персистентный контекст проекта — основное пространство имён агента |

### Переменные окружения

| Переменная | Сервер | Обязательно | Описание |
|------------|--------|-------------|----------|
| `CONTEXT7_API_KEY` | context7 | Нет | Увеличивает лимиты запросов. Получить на [context7.com](https://context7.com) |

Установите в профиле shell (`~/.bashrc`, `~/.zshrc`):

```bash
export CONTEXT7_API_KEY=your_key_here
```

## OpenSpec CLI

OpenSpec — Spec-driven development (SDD) фреймворк для AI coding assistants. Репозиторий: [github.com/Fission-AI/OpenSpec](https://github.com/Fission-AI/OpenSpec)

### Требования

- **Node.js 20.19.0** или выше

### Локальная установка

```bash
npm install @fission-ai/openspec@latest
openspec --version
```

Подробнее: [Документация OpenSpec](https://github.com/Fission-AI/OpenSpec/blob/main/docs/getting-started.md)


## Установка в новый проект

1. Скопировать содержимое данного проекта кроме директорий/файлов в свой проект:
   - openspec
   - README.md
   - .gitignore 
   - всех директорий/файлов в .gitignoew
2. Установите необходимые переменные окружения в профиле shell

## Инициализация Memory Bank

Для инициализации Memory Bank в новом проекте нужно вызвать две команды:
   - memory-bank-analyst_initialize_memory_bank(path="memory-bank/analyst")
   - memory-bank-developer_initialize_memory_bank(path="memory-bank/developer")

Или из промпта/скрипта:
- Tool: memory-bank-analyst_initialize_memory_bank, path: "memory-bank/analyst"
- Tool: memory-bank-developer_initialize_memory_bank, path: "memory-bank/developer"