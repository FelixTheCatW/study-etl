# Финальный проект блока 10 — интернет-магазин

## Задача
Превратить данные оформленных заказов в проверенный BI-отчёт.

## Архитектура
RAW CSV → pandas ETL → CLEAN CSV → Spark/Parquet (Silver) → Spark Gold → BI HTML.

## Запуск
Откройте блокнот SOLVED в Colab или Jupyter и выполните ячейки сверху вниз.
Зависимости: pandas, matplotlib, pyspark==4.0.1 и совместимая Java.

## Результаты
- data/clean/orders_clean.csv — проверенные заказы;
- data/silver/orders_parquet/ — Parquet;
- data/mart/category_metrics.csv и daily_metrics.csv — витрины;
- reports/bi_report.html, category_chart.png, kpi.json — BI-отчёт.

Для VS Code: перенесите функции обработки в src/final_pipeline.py,
создайте main.py, вызывающий их в порядке Extract → Transform → Quality → Spark → BI.

*Стоимость оформленных заказов — не подтверждённая выручка.*
