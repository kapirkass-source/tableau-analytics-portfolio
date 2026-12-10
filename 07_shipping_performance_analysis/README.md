# Order Fulfillment & Shipping Performance Analysis

**Tableau | Logistics Analytics | Operations Analytics | Geospatial Visualization**

[View Interactive Dashboard on Tableau Public](https://public.tableau.com/app/profile/iryna.vodolazska/viz/OrderFulfillmentShippingPerformanceAnalysis/Dashboard2)

## Dashboard Preview / Визуализация проекта

![Shipping performance dashboard](shipping_performance_dashboard.png)

## EN — Project Overview

### Business Objective

Analyze order-to-shipment lead times, compare shipping modes and identify geographic differences in fulfillment performance across US states.

### Methodology

- Shipping days: DATEDIFF('day', [Order Date], [Ship Date]).
- Average shipping days: arithmetic mean of shipping days across source rows, displayed as whole numbers.
- Unique orders: COUNTD([Order ID]) rather than COUNT([Order ID]).
- Bar chart, packed bubbles and geographic map.
- Interactive filters by customer segment, shipping mode and order date.

### Key Results

| Shipping mode | Average shipping days (rounded) |
|---|---:|
| Same Day | 0 |
| First Class | 2 |
| Second Class | 3 |
| Standard Class | 5 |

| Shipping time | Unique orders (selected groups) |
|---|---:|
| 2 days | 675 |
| 4 days | 1,403 |
| 5 days | 1,084 |
| 6 days | 596 |

### Findings and Recommendations

- Four days is the largest displayed shipping-time group.
- Standard Class has the longest displayed average time to shipment.
- Investigate regional differences while controlling for shipping mode and customer segment.
- Monitor order-level lead times and compare them with documented service targets before assessing fulfillment efficiency.

### Data Quality and Limitations

Replacing COUNT with COUNTD avoids counting repeated order identifiers within each displayed group. Shipping time measures the interval before shipment, not delivery to the customer. Average shipping days remain weighted by source rows rather than equally by unique order. No independent reconciliation of source records or service-level compliance assessment was performed. Results are based on the final dashboard screenshot.

---

## RU — Описание проекта

### Бизнес-задача

Проанализировать сроки отправки заказов, сравнить способы отправки и выявить географические различия по штатам США.

### Методология

- Срок отправки: DATEDIFF('day', [Order Date], [Ship Date]).
- Средний срок отправки: среднее по строкам исходных данных с отображением целого числа дней.
- Уникальные заказы: COUNTD([Order ID]) вместо COUNT([Order ID]).
- Столбчатая и пузырьковая диаграммы, географическая карта.
- Интерактивные фильтры по клиентскому сегменту, способу отправки и дате заказа.

### Основные результаты

| Способ отправки | Средний срок отправки (округлённо), дней |
|---|---:|
| Same Day | 0 |
| First Class | 2 |
| Second Class | 3 |
| Standard Class | 5 |

| Срок отправки | Уникальные заказы (отдельные группы) |
|---|---:|
| 2 дня | 675 |
| 4 дня | 1 403 |
| 5 дней | 1 084 |
| 6 дней | 596 |

### Выводы и рекомендации

- Наиболее многочисленная отображаемая группа — заказы, отправленные через четыре дня.
- Standard Class характеризуется наибольшим отображаемым средним сроком отправки.
- Рекомендуется исследовать региональные различия с учётом способов отправки и клиентских сегментов.
- Для оценки эффективности исполнения заказов необходимо сопоставить сроки на уровне уникальных заказов с установленными нормативами обслуживания.

### Качество данных и ограничения

Замена COUNT на COUNTD исключает повторный подсчёт идентификаторов заказов внутри каждой отображаемой группы. Показатель характеризует время до отправки, а не до фактической доставки покупателю. Среднее время рассчитывается по строкам данных, а не с одинаковым весом каждого уникального заказа. Независимая сверка исходных записей и оценка соблюдения нормативов не проводились. Результаты приведены по финальному скриншоту дашборда.

---

*Educational portfolio project by Iryna Vodolazska.*
