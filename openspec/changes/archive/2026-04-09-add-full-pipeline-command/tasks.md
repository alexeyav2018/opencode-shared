## 1. Конфигурация Memory Bank MCP серверов

- [x] 1.1 Добавить определение MCP сервера `memory-bank-analyst` в `opencode.json` с параметром `--folder memory-bank/analyst`
- [x] 1.2 Добавить определение MCP сервера `memory-bank-developer` в `opencode.json` с параметром `--folder memory-bank/developer`

## 2. Субагент analyst

- [x] 2.1 Создать файл `.opencode/agents/analyst.md` с frontmatter (description, mode: subagent, permission: edit deny / bash allow) и системным промптом аналитика
- [x] 2.2 В системном промпте analyst описать три фазы: explore (интерактивный диалог, исследование кодовой базы), propose (создание артефактов OpenSpec, согласование с пользователем), archive (sync specs + архивирование)
- [x] 2.3 В системном промпте analyst описать протокол перехода explore -> propose: analyst предлагает, пользователь явно подтверждает
- [x] 2.4 В системном промпте analyst описать работу с Memory Bank: читать `memory-bank` (default) + `memory-bank-analyst`, писать только в `memory-bank-analyst`

## 3. Субагент developer

- [x] 3.1 Создать файл `.opencode/agents/developer.md` с frontmatter (description, mode: subagent, permission: edit allow / bash allow) и системным промптом разработчика
- [x] 3.2 В системном промпте developer описать baseline: снятие build+test перед реализацией, фиксация pre-existing failures, gate-логика (стоп если build fail)
- [x] 3.3 В системном промпте developer описать получение команд build/test: проверить Memory Bank, если нет -- спросить пользователя, сохранить
- [x] 3.4 В системном промпте developer описать реализацию задач через skill openspec-apply-change (автономно, с паузой при неясности)
- [x] 3.5 В системном промпте developer описать verify-цикл: build -> test -> сравнение с baseline -> fix loop (до 5 попыток, затем пауза)
- [x] 3.6 В системном промпте developer описать работу с Memory Bank: читать `memory-bank` (default) + `memory-bank-developer`, писать только в `memory-bank-developer`, сохранять команды build/test, стандарты кода, архитектуру

## 4. Slash-команда /opsx-full

- [x] 4.1 Создать файл `.opencode/command/opsx-full.md` с description и инструкцией для активации skill `openspec-full-pipeline`

## 5. Skill openspec-full-pipeline

- [x] 5.1 Создать файл `.opencode/skills/openspec-full-pipeline/SKILL.md` с frontmatter (name, description, metadata)
- [x] 5.2 В skill описать этап 1: запуск Task(analyst) для explore + propose с промптом, содержащим описание задачи
- [x] 5.3 В skill описать этап 2: запуск Task(developer) для baseline + apply + verify с промптом, содержащим имя change
- [x] 5.4 В skill описать этап 3: запуск Task(analyst) для archive с промптом, содержащим имя change
- [x] 5.5 В skill описать промежуточные отчёты между этапами и финальный сводный отчёт
- [x] 5.6 В skill описать обработку ошибок: остановка pipeline при блокировке субагента, информирование пользователя

## 6. Обновление спецификаций проекта

- [x] 6.1 Обновить AGENTS.md: добавить описание субагентов analyst и developer в секцию Agent Namespace Convention, добавить описание Memory Bank пространств analyst и developer
