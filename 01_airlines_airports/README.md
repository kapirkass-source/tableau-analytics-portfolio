# Airlines & Airports Performance Analysis

**Tableau | Business Intelligence | Operational Analytics | Data Quality**

[View Interactive Dashboard on Tableau Public](https://public.tableau.com/app/profile/iryna.vodolazska/viz/AirlinesAirportsPerformance/Dashboard1)

## Dashboard Preview / Визуализация проекта

### Airlines Performance

![Airlines Performance](airlines.png)

### Airports Performance

![Airports Performance](airports.png)

---

## EN — Project Overview

### Business Objective

Analyze airline and airport operational performance, identify flight delay and cancellation patterns, evaluate route traffic intensity, and identify airports requiring operational improvements.

### Dataset

- Reporting period: January–December 2015
- 250,000 flight records
- 14 airlines
- 322 airports in the reference dataset
- 4,432 valid IATA routes

### Tools and Analytical Methods

- Tableau Desktop / Tableau Public
- Data modeling and validation
- Calculated fields and FIXED LOD expressions
- Dynamic parameters and interactive filters
- KPI analysis
- Airline performance benchmarking
- Airport and route segmentation
- Seasonal trend analysis
- Geospatial analysis
- Python for independent KPI validation

### Dashboard 1 — Airlines Performance

The dashboard provides an overview of airline operational performance, including delay frequency, average delay duration, severe delays, cancellations, airline rankings, and monthly flight volume.

| KPI | Value |
|---|---:|
| Flight delay share (≥15 min) | 18.28% |
| Average positive delay | 33.00 min |
| Severe delay share (>120 min) | 1.98% |
| Cancellation share | 1.52% |

### Dashboard 2 — Airports Performance

The dashboard evaluates airport performance, route traffic intensity, delay and cancellation rates across airport traffic groups, and identifies airports exceeding their group performance benchmarks.

| KPI | Value |
|---|---:|
| Valid IATA routes | 4,432 |
| Average flights per valid route | 52 |
| Cancelled flights | 3,702 |
| Weather-related cancellations | 2,008 |

### Key Analytical Findings

- Spirit Air Lines and Frontier Airlines recorded the highest shares of positive flight delays: 48.9% and 44.7%, respectively.
- American Eagle Airlines recorded the highest cancellation rate at 4.7%.
- The highest monthly delay shares were observed in June (41.2%) and February (41.0%).
- September recorded the lowest monthly delay share at 28.4%.
- Weather-related cancellations accounted for 54.24% of cancellations among flights with valid airport identifiers.
- Airport traffic segmentation enables performance comparisons between airports with similar traffic volumes.

### Business Recommendations

- Prioritize operational reviews of airlines with consistently high delay and cancellation rates.
- Consider seasonal delay patterns when planning operational resources.
- Review airport-specific bottlenecks using traffic-group benchmarks.
- Evaluate weather-related disruption management procedures.

### Data Quality and Validation

During data validation, 20,641 flight records (8.26%) were identified as containing airport identifiers that could not be matched to the IATA reference dataset.

As a methodological decision within this educational project, these records were retained for airline performance analysis but excluded from airport and route analysis.

The airport analysis therefore covers 229,359 flight records.

Core KPIs were independently recalculated using Python and compared with Tableau dashboard results. Interactive filters and parameters were tested in Tableau.

### Project Files

- Tableau packaged workbook (.twbx)
- Airlines performance dashboard screenshot
- Airports performance dashboard screenshot

---

## RU — Описание проекта

### Бизнес-задача

Проанализировать операционную эффективность авиакомпаний и аэропортов, выявить закономерности задержек и отмен рейсов, оценить интенсивность авиасообщения и определить аэропорты, требующие повышения операционной эффективности.

### Исходные данные

- Период исследования: январь–декабрь 2015 года
- 250 000 записей о рейсах
- 14 авиакомпаний
- 322 аэропорта в справочнике
- 4 432 валидных маршрута IATA

### Инструменты и методы анализа

- Tableau Desktop / Tableau Public
- Моделирование и проверка качества данных
- Вычисляемые поля и FIXED LOD Expressions
- Динамические параметры и интерактивные фильтры
- Анализ KPI
- Сравнительный анализ авиакомпаний
- Сегментация аэропортов и маршрутов
- Анализ сезонной динамики
- Географический анализ
- Независимая проверка KPI с использованием Python

### Основные результаты

| Показатель | Значение |
|---|---:|
| Доля задержек ≥15 минут | 18,28% |
| Средняя положительная задержка | 33 минуты |
| Доля задержек более 120 минут | 1,98% |
| Доля отменённых рейсов | 1,52% |
| Валидные маршруты IATA | 4 432 |
| Среднее количество рейсов на валидный маршрут | 52 |
| Отменённые рейсы в выборке аэропортов | 3 702 |
| Отмены по погодным причинам | 2 008 |

### Ключевые аналитические выводы

- Наибольшая доля положительных задержек наблюдается у Spirit Air Lines (48,9%) и Frontier Airlines (44,7%).
- American Eagle Airlines имеет наибольшую долю отменённых рейсов — 4,7%.
- Максимальная доля положительных задержек наблюдается в июне (41,2%) и феврале (41,0%).
- Минимальная доля задержек зафиксирована в сентябре — 28,4%.
- Погодные условия являются причиной 54,24% отмен среди рейсов с валидными идентификаторами аэропортов.
- Сегментация аэропортов по интенсивности авиасообщения позволяет сравнивать операционные показатели аэропортов сопоставимого масштаба.

### Бизнес-рекомендации

- Провести дополнительный анализ операционных процессов авиакомпаний с высокой долей задержек и отмен.
- Учитывать сезонную динамику при планировании операционных ресурсов.
- Выявлять проблемные аэропорты посредством сравнения с групповыми показателями.
- Оценить эффективность процессов управления погодными рисками.

### Качество данных и ограничения исследования

В ходе проверки качества данных выявлено 20 641 запись о рейсах (8,26% общей выборки), содержащая идентификаторы аэропортов, не сопоставимые со справочником IATA.

В рамках учебного проекта принято методологическое решение сохранить данные записи в анализе авиакомпаний, исключив их из анализа аэропортов и маршрутов.

Таким образом, анализ аэропортов охватывает 229 359 записей о рейсах.

Основные KPI независимо пересчитаны с использованием Python и сопоставлены с результатами Tableau. Работоспособность интерактивных фильтров и параметров проверена в Tableau.

### Интерактивный дашборд

[Открыть проект в Tableau Public](https://public.tableau.com/app/profile/iryna.vodolazska/viz/AirlinesAirportsPerformance/Dashboard1)

---

*Educational portfolio project by Iryna Vodolazska.*
