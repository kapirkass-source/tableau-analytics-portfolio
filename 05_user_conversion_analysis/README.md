# User Conversion & Sales Funnel Analysis

**Tableau | Product Analytics | Funnel Analysis | Conversion Optimization**

[View Interactive Dashboard on Tableau Public](https://public.tableau.com/app/profile/iryna.vodolazska/viz/UserConversionSalesFunnelAnalysis/HW_3_6_1)

## Dashboard Preview / Визуализация проекта

![User conversion funnel dashboard](conversion_funnel_dashboard.png)

## EN — Project Overview

### Business Objective

Analyze the user journey from registration to first payment, identify potential conversion bottlenecks and prioritize hypotheses for improving onboarding and monetization.

### Analytical Approach

- Six-stage funnel with user counts and conversion relative to registration.
- Distinct user counts, calculated fields and date calculations in Tableau.
- Comparison of average time from registration to the selected stage by registration month.
- Interactive stage selector and sequential blue color palette.

### Funnel Performance

| Stage | Users | Relative to registration | Relative to previous stage |
|---|---:|---:|---:|
| Registration | 8,460 | 100.00% | — |
| Email verification | 6,267 | 74.08% | 74.08% |
| Profile completion | 4,660 | 55.08% | 74.36% |
| Setup completion | 3,106 | 36.71% | 66.65% |
| Trial start | 1,948 | 23.03% | 62.72% |
| First payment | 577 | 6.82% | 29.62% |

### Key Findings and Recommendations

- First-payment users represent 6.82% of registered users.
- The largest absolute difference between adjacent stage counts is 2,193 users, between registration and email verification.
- The largest relative decline in stage counts is 70.38%, between trial start and first payment.
- Prioritize investigation of trial-to-payment friction, pricing, payment usability and trial expiration reminders.
- Validate hypotheses through controlled A/B tests before implementing changes.

### Limitations

Stage ratios are calculated from displayed user counts. Sequential event completion and cohort maturity have not been independently validated, so adjacent-stage ratios should not be interpreted as verified individual transition probabilities. Average days are displayed as whole numbers. Dashboard functionality and appearance were confirmed by the author in Tableau; no independent numerical reconciliation was performed.

---

## RU — Описание проекта

### Бизнес-задача

Проанализировать путь пользователя от регистрации до первой оплаты, выявить потенциальные узкие места воронки и определить приоритетные гипотезы для повышения конверсии и монетизации.

### Методы анализа

- Воронка из шести этапов с количеством пользователей и конверсией относительно регистрации.
- Подсчёт уникальных пользователей, расчётные поля и функции дат в Tableau.
- Анализ среднего времени от регистрации до выбранного этапа по месяцам регистрации.
- Интерактивный выбор этапа и последовательная синяя цветовая палитра.

### Показатели воронки

| Этап | Пользователи | От регистрации | От предыдущего этапа |
|---|---:|---:|---:|
| Регистрация | 8 460 | 100,00% | — |
| Подтверждение email | 6 267 | 74,08% | 74,08% |
| Заполнение профиля | 4 660 | 55,08% | 74,36% |
| Завершение настройки | 3 106 | 36,71% | 66,65% |
| Начало пробного периода | 1 948 | 23,03% | 62,72% |
| Первая оплата | 577 | 6,82% | 29,62% |

### Выводы и рекомендации

- Количество пользователей с первой оплатой составляет 6,82% от количества зарегистрированных.
- Наибольшая абсолютная разница между соседними этапами — 2 193 пользователя, между регистрацией и подтверждением email.
- Наибольшее относительное снижение численности — 70,38%, между пробным периодом и первой оплатой.
- Приоритетное направление исследования — переход к оплате, включая тарифы, удобство оплаты и напоминания об окончании пробного периода.
- Предлагаемые гипотезы необходимо проверять посредством контролируемых A/B-тестов.

### Ограничения

Отношения рассчитаны по отображаемому количеству пользователей на этапах. Последовательность событий на уровне пользователей и зрелость когорт независимо не проверялись, поэтому отношения численности соседних этапов не следует считать подтверждёнными вероятностями индивидуальных переходов. Среднее количество дней отображается целым числом. Работоспособность и внешний вид подтверждены автором в Tableau; независимый числовой пересчёт не проводился.

---

*Educational portfolio project by Iryna Vodolazska.*
