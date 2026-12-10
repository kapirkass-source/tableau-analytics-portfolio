# Recurring Revenue & Customer Retention Analysis

**Tableau | Product Analytics | Revenue Analysis | Customer Retention**

[View Interactive Dashboard on Tableau Public](https://public.tableau.com/app/profile/iryna.vodolazska/viz/RecurringRevenueCustomerRetention/FP_2)

## Dashboard Preview / Визуализация проекта

![Revenue and retention dashboard](revenue_dashboard.png)

## EN — Project Overview

### Business Objective

Analyze monthly revenue dynamics, paying customer activity and observed payment cessation to identify potential retention risks and opportunities for revenue growth.

### Data and Tools

- Payment and user data embedded in the packaged Tableau workbook.
- Tableau calculated fields, FIXED LOD expressions, distinct user counts, date calculations and interactive visualizations.
- Analysis of monthly payments in 2022.

### Metrics and Methodology

| Metric | Definition |
|---|---|
| MRR | Monthly recorded payment revenue, used as a recurring revenue proxy |
| New MRR | Revenue from users in their first payment month |
| Paid Users | Distinct paying users |
| ARPPU | Monthly revenue divided by distinct paying users |
| Observed Exits | Users whose last recorded payment falls in the month, excluding the final observation month |
| Observed Exit Share | Observed exits divided by paying users in the same month |
| Final-Month Revenue | Revenue from users in their last recorded payment month, excluding the final observation month |
| Observed Customer Revenue | Average of user-level cumulative recorded revenue across underlying records |
| Observed Payment Span | Rounded average of months between first and last recorded payments across underlying records |

### Findings and Business Applications

- The dashboard shows growth in monthly payment revenue and paying users through much of the observation period.
- Comparing new revenue with final-month revenue helps identify periods requiring further retention analysis.
- ARPPU and paying user dynamics help distinguish changes in monetization from changes in customer activity.
- Further analysis could investigate retention by cohort and customer segment and validate payment cessation against subscription status.

### Limitations

Observed exits are not confirmed subscription cancellations. The last observation month is excluded from exit metrics to reduce end-of-period bias. Observed Exit Share is not conventional customer churn rate, and final-month revenue is not confirmed lost recurring revenue. Observed customer revenue and payment span are historical, record-weighted measures rather than predictive LTV or unbiased customer-level lifetime estimates. Dashboard functionality was checked in Tableau; an independent numerical reconciliation was not performed.

---

## RU — Описание проекта

### Бизнес-задача

Проанализировать динамику ежемесячной выручки, активность платящих пользователей и наблюдаемое прекращение платежей для выявления рисков удержания и возможностей роста выручки.

### Данные и инструменты

- Данные о платежах и пользователях встроены в рабочую книгу Tableau.
- Расчётные поля, FIXED LOD, подсчёт уникальных пользователей, функции дат и интерактивные визуализации.
- Анализ ежемесячных платежей за 2022 год.

### Метрики и методология

| Метрика | Определение |
|---|---|
| MRR | Ежемесячная выручка по платежам как приближение регулярной выручки |
| New MRR | Выручка пользователей в первом месяце оплаты |
| Paid Users | Уникальные платящие пользователи |
| ARPPU | Выручка за месяц / количество платящих пользователей |
| Observed Exits | Пользователи, последний зафиксированный платёж которых приходится на данный месяц, кроме последнего месяца наблюдения |
| Observed Exit Share | Доля таких пользователей среди платящих пользователей текущего месяца |
| Final-Month Revenue | Выручка пользователей за их последний месяц оплаты, кроме последнего месяца наблюдения |
| Observed Customer Revenue | Средняя накопленная выручка на уровне пользователя с усреднением по записям |
| Observed Payment Span | Округлённая средняя разница в месяцах между первым и последним платежами с усреднением по записям |

### Выводы и рекомендации

- На протяжении значительной части периода наблюдается рост ежемесячной выручки и числа платящих пользователей.
- Сопоставление новой выручки и выручки последнего месяца оплаты помогает выделить периоды для дополнительного анализа удержания.
- Совместный анализ ARPPU и количества платящих пользователей помогает разделить изменения монетизации и клиентской активности.
- Для дальнейшего исследования рекомендуется когортный анализ и проверка прекращения платежей по статусам подписок.

### Ограничения

Последний наблюдаемый платёж не подтверждает окончательный уход клиента. Последний месяц наблюдения исключён из метрик прекращения платежей. Observed Exit Share не является классическим Churn Rate, а Final-Month Revenue — подтверждённой потерей регулярной выручки. Накопленная выручка и период платежей являются историческими показателями, взвешенными по записям, а не прогнозным LTV или невзвешенными оценками на уровне клиентов. Работоспособность проверена в Tableau; независимый числовой пересчёт не проводился.

---

*Educational portfolio project by Iryna Vodolazska.*
