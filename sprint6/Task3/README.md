# Задание 3. Целевая архитектура данных и аналитическая платформа

| Файл | Содержание |
|---|---|
| [target-data-architecture.md](./target-data-architecture.md) | Компоненты To-Be (12 месяцев) по слоям, основные потоки, отличия от промежуточного состояния |
| [architecture-options.md](./architecture-options.md) | Сравнение DWH на PostgreSQL, Data Lakehouse и Data Mesh; выбор гибридного подхода |
| [dwh-lakehouse.md](./dwh-lakehouse.md) | DWH и Lakehouse для кейса, подход на 3 и 12 месяцев, роль Iceberg и Trino, что где хранится, ограничения |
| [data-pipelines.md](./data-pipelines.md) | 7 пайплайнов, в том числе простой пайплайн Group DWH на PostgreSQL; 2 сценария больших данных |
| [analytical-model.md](./analytical-model.md) | Схема «звезда» для операций клиентов и обоснование для OLAP |
| [data-products.md](./data-products.md) | 5 доменных data products, связанных с BIAN |
| [diagrams/target-data-architecture.drawio](./diagrams/target-data-architecture.drawio) | Схема целевой архитектуры данных |
| [diagrams/star-schema.drawio](./diagrams/star-schema.drawio) | Схема «звезда» |

## Ключевые решения

1. **Гибрид «DWH + Lakehouse + элементы Data Mesh».** DWH отвечает за регламентированную и управленческую отчётность: на 3 месяца — PostgreSQL, на 12 — MPP на базе PostgreSQL. Lakehouse на Iceberg + Trino хранит историю и события и обслуживает ML. Data products с доменными владельцами работают на общей платформе.
2. **OLTP и OLAP полностью разделены:** Debezium CDC → Kafka → DWH staging и Lakehouse, плюс контролируемые batch-снимки. Аналитики к АБС не обращаются.
3. **Регуляторная отчётность — только из DWH.** Lakehouse используется для неё лишь как источник агрегатов из curated-зоны с такими же контролями.
4. **Управляемость:** Airflow оркестрирует, dbt трансформирует и тестирует, DataHub хранит каталог, глоссарий на основе BIAN, lineage и карточки data products.
