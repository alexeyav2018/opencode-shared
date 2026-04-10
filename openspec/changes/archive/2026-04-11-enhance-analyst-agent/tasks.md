## 1. Permissions в analyst.md frontmatter

- [x] 1.1 Добавить `question: allow` в секцию `permission` frontmatter
- [x] 1.2 Добавить `serena_*: deny` — deny-by-default для всех Serena tools
- [x] 1.3 Добавить allow-правила для read tools: `serena_find_*: allow`, `serena_get_*: allow`, `serena_search_*: allow`, `serena_list_dir: allow`

## 2. Промпт analyst.md — Serena инструкции

- [x] 2.1 Добавить секцию «Инструменты Serena (только чтение)» с полным списком 6 разрешённых read tools и примерами использования
- [x] 2.2 Добавить секцию «Запрещённые инструменты» с явным запретом Serena memory tools и указанием использовать `memory-bank-analyst`
- [x] 2.3 Обновить упоминание Serena tools в Phase 1: Understand — расширить список до всех 6 read tools

## 3. Промпт analyst.md — checkpoint'ы через question tool

- [x] 3.1 Заменить текстовый transition в Phase 1: Understand на обязательный вызов `question` tool с опциями на русском: «Перейти к Formalize (Рекомендуется)», «Продолжить исследование», «Остановиться, у меня достаточно информации»
- [x] 3.2 Добавить обязательный checkpoint в конце Phase 2: Formalize через `question` tool с опциями: «Всё хорошо, завершить (Рекомендуется)», «Есть замечания, нужна доработка»
- [x] 3.3 Добавить инструкцию об итерации: при выборе «Есть замечания» — запросить детали, внести правки, повторить checkpoint

## 4. Обновление сопутствующих файлов

- [x] 4.1 Обновить AGENTS.md — в таблице subagent roles отразить что analyst имеет read-only доступ к Serena code navigation tools
- [x] 4.2 Обновить Serena memory `project/overview` — отразить новые capabilities analyst'а
