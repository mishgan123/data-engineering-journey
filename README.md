# Data Engineering Journey (цель: Middle)

## Профиль
- Опыт: 5 лет в IT (техподдержка ОФД: Linux, grep, логи, Elastic, базовый SQL).
- Темп: 8–14 ч/неделю.
- Формат обучения: теория → задачи → разбор (как на Stepik / «Специалисте»).
- Наставники: AI-ассистент (я) + Gemini (упрощённый, в браузере).
- Цель: Middle Data Engineer / Big Data Engineer.

## Вектор (зачем это всё)
- Хочу быть инженером, **от которого зависит ИИ**: строить и держать систему (данные, пайплайны, инфраструктуру, надёжность), без которой модели и LLM не работают.
- Не аналитик данных. Аналитика — только как **смежный навык**: понимать метрики и бизнес-логику, чтобы данные были осмысленными.
- Хочу независимость, удалёнку, инженерную «рукастость»: сам закрываю задачу от источника до витрины.
- Резервные треки при просадке рынка: разработчик SQL/БД, Python-разработчик (backend/data), AI-инженер (агенты, text2sql, LLM-workflows).

## Этап 1. Python (в процессе)
- [x] Stepik «Поколение Python»: модули 1–7
- [ ] Stepik «Поколение Python»: модули 8–13 (строки, списки, функции, файлы)
- [ ] Модуль 1 (мой): строки, списки, dict, функции, файлы — задачи 1.1–1.7
- [ ] Модуль 2 (мой): JSON, requests, logging, argparse
- [ ] Мини-проект: парсер логов ОФД (Python + CLI + тесты)

## Этап 2. Git и GitHub (не начат)
- [ ] Установлен Git, настроен user.name / user.email
- [ ] Создан репозиторий `data-engineering-journey`
- [ ] `.gitignore` (venv, *.log, .env, __pycache__)
- [ ] Первый коммит + push на GitHub
- [ ] Ветка + merge (локально)
- [ ] Pull Request на GitHub

## Этап 3. SQL уровня разработчика (полигон: MS SQL Enterprise + PostgreSQL)
- [ ] Каждую задачу решаю на двух диалектах, различия фиксирую прямо в конспекте темы (не в отдельном файле) 
- [ ] MS SQL: различия синтаксиса (TOP, ISNULL, PIVOT, даты) — вести отдельный файл
- [ ] PostgreSQL + DBeaver, демо-база «Авиаперевозки»
- [ ] Модуль 1: реляционная модель, SELECT, WHERE, ORDER BY, LIMIT
- [ ] Модуль 2: GROUP BY, HAVING, агрегаты
- [ ] Модуль 3: JOIN (INNER/LEFT/RIGHT/FULL), подзапросы
- [ ] Полигон: MS SQL Enterprise (основной) + PostgreSQL (сравнение диалектов)
- [ ] Клиент: SSMS / Azure Data Studio (для MS SQL) + DBeaver (для обоих)
## Этап 3.5. Программирование в БД и оптимизация (MS SQL-фокус)
- [ ] Переменные (DECLARE @x)
- [ ] Табличные переменные (DECLARE @t TABLE) — и почему у них нет статистики
- [ ] Временные таблицы (#temp) — и чем они лучше табличных переменных по плану
- [ ] CTE vs temp table: когда материализуется, когда нет
- [ ] Execution Plan: чтение плана, статистика, почему запрос медленный

- [ ] Условные: CASE, COALESCE, NULLIF, ISNULL (MS SQL)
- [ ] Различия PG vs MS SQL — вести файл `sql/functions-differences.md`
- [ ] Модуль 4: CTE (WITH), рекурсивные CTE
## Этап 3.6. Функции SQL (PostgreSQL + MS SQL)
- [ ] Текстовые: LENGTH/LEN, UPPER/LOWER, TRIM/LTRIM/RTRIM, SUBSTRING, REPLACE, CONCAT
- [ ] Строковые: POSITION/CHARINDEX, LEFT/RIGHT, LPAD/RPAD, STRING_AGG/STRING_SPLIT
- [ ] Даты и время: NOW/GETDATE, DATEADD, DATEDIFF, DATEPART, EXTRACT, форматирование (TO_CHAR/FORMAT)
- [ ] Приведение типов: CAST, CONVERT, TRY_CAST/TRY_CONVERT
- [ ] Регулярные выражения: PostgreSQL (~, ~*, REGEXP_REPLACE, REGEXP_MATCHES), MS SQL (ограниченно, через 
LIKE или CLR — знать ограничения)
- [ ] Модуль 5: оконные функции (ROW_NUMBER, RANK, LAG/LEAD, фреймы)
- [ ] Модуль 6: проектирование БД, типы, JSONB, транзакции
- [ ] Модуль 7: индексы (B-Tree, GIN, INCLUDE), EXPLAIN ANALYZE
- [ ] Практика: 5 задач по чекам (базовые выборки)

## Этап 3.7. Elasticsearch (профессиональный уровень)
- [ ] Основы: индексы, документы, маппинги, анализаторы, шарды/реплики
- [ ] Query DSL: match, term, range, bool, multi_match — полное покрытие
- [ ] Агрегации: metric, bucket, pipeline; sub-aggregations
- [ ] Управление жизненным циклом индексов (ILM), шаблоны, data streams
- [ ] Кластер: health, nodes, шардирование, репликация, troubleshooting
- [ ] **Bash + curl**: индексация, поиск, обновление, bulk, управление кластером через REST API
- [ ] **Python (elasticsearch-py)**: базовый клиент, DSL-модуль (Search, Q, Document), интеграция в пайплайны
- [ ] **ES|QL**: базовые запросы (если версия поддерживает)
- [ ] Мини-проект: пайплайн «логи ОФД → Elasticsearch → поиск/агрегация через Python»

## Этап 4. Linux для инженера (по запросу)
- [ ] Файловая система, права, процессы
- [ ] grep/sed/awk, пайпы, перенаправления
- [ ] systemd, journalctl, cron
- [ ] Сеть: ss, curl, ping, DNS
- [ ] Bash-скрипты (аргументы, условия, циклы, exit codes)

## Этап 5. Docker (не начат)
- [ ] Образ, контейнер, volume, network
- [ ] Dockerfile
- [ ] docker-compose (Python + PostgreSQL)

## Этап 6. Airflow (не начат)
- [ ] DAG, операторы, сенсоры, зависимости
- [ ] Ретраи, backfill, XCom
- [ ] DAG: API → S3/локально → PostgreSQL

## Этап 7. Хранилища (не начат)
- [ ] ClickHouse: движки, партиционирование, аналитические запросы
- [ ] Greenplum: отличия от PostgreSQL, распределение

## Этап 8. Spark и Kafka (не начат)
- [ ] PySpark: DataFrame API, Parquet, shuffle, Spark SQL
- [ ] Kafka: producer/consumer, топики, партиции (локально в Docker)
- [ ] Spark-джоба: Kafka/файлы → ClickHouse/Parquet

## Этап 9. AI-инфраструктура и MLOps (добавлено)
- [ ] Понимание, как данные доходят до модели (pipeline → feature store → обучение → инференс)
- [ ] Версионирование данных и моделей (хотя бы на уровне концепций)
- [ ] Контроль качества данных для ИИ (валидация, мониторинг дрейфа — базово)
- [ ] AI-инструменты в работе инженера: LLM для генерации кода, text2sql, проверка выводов ИИ
- [ ] Понимание, где ИИ врёт и как это ловить (SQL, конфиги, архитектурные советы)

## Этап 10. Разработка AI-ассистентов (свой агент в VS Code)
- [ ] LLM API: DeepSeek / OpenAI / Anthropic — запросы, токены, стриминг
- [ ] MCP (Model Context Protocol): как модель получает доступ к инструментам
- [ ] Разбор открытых агентов: Continue, Cline, Roo Code — как устроены
- [ ] Расширение VS Code: TypeScript API или Python LSP-сервер
- [ ] Контекст проекта: индексация репозитория, эмбеддинги, векторный поиск (Elasticsearch)
- [ ] Агентная логика: чтение файлов, предложение изменений, запуск команд с разрешения
- [ ] Мини-проект: свой ассистент, который отвечает на вопросы по твоему репозиторию

## Сквозной проект
- [ ] Пайплайн логов ОФД: Python-парсер → S3/локально → Airflow DAG → PostgreSQL/ClickHouse → дашборд

## Журнал (что сделано)
- 2026-11-21: начали SQL, зафиксировали шапку.
- 2026-11-21: зафиксирован вектор — «инженер, от которого зависит ИИ»; аналитика — смежный навык; добавлен Этап 9 (AI-инфраструктура и MLOps); прописаны резервные карьерные треки.

## Журнал (что не сделано)
## TODO на 2026-11-22 (GitHub)
- [ ] Создать репозиторий `data-engineering-journey` на GitHub (Public, без README/.gitignore)
- [ ] Загрузить README.md через «uploading an existing file»
- [ ] Commit message: `add roadmap`
- [ ] Проверить, что файл отображается на главной

## 2026-11-21: прочитал про зарплаты Middle — понял, зачем всё это. Слёзы. Запомнить это чувство



Вариант 2: Отдельный файл на каждую тему (рекомендую)

text
data-engineering-journey/
├── README.md              ← шапка + оглавление (ссылки на файлы)
├── sql/
│   ├── module-1-basics.md
│   ├── module-2-group-by.md
│   └── ...
├── python/
│   ├── module-1-strings.md
│   └── ...
├── linux/
│   └── bash-basics.md
└── docker/
    └── docker-basics.md
Плюс: каждый модуль — отдельный файл, легко открыть, легко коммитить по одному. В README.md делаешь оглавление со ссылками:

markdown
## Оглавление
- [SQL: Модуль 1 — основы](sql/module-1-basics.md)
- [Python: Модуль 1 — строки](python/module-1-strings.md)

