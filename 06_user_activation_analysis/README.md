# User Activation & Conversion Dynamics

**Tableau | Product Analytics | Cohort Analysis | User Activation**

[View Interactive Dashboard on Tableau Public](https://public.tableau.com/app/profile/iryna.vodolazska/viz/UserActivationConversionDynamics/Dashboard1)

## Dashboard Preview / Визуализация проекта

![User activation dashboard](user_activation_dashboard.png)

## EN — Project Overview

### Business Objective

Monitor user activation, compare registration cohorts and identify opportunities to reduce time to trial and first payment.

### Key Metrics

| Metric | Value |
|---|---:|
| Registered users | 8,460 |
| Trial users | 1,948 |
| Paying users | 577 |
| Trial users / registered users | 23.03% |
| Paying users / trial users | 29.62% |
| Paying users / registered users | 6.82% |

### Methodology

- Three-stage activation funnel with distinct user counts.
- Registration cohorts grouped by first registration month.
- Cohort trial conversion: registered users with an observed first trial on or after registration divided by registered users in the same cohort.
- Time to selected stage based on first observed event dates; negative intervals excluded and average days displayed as whole numbers.
- Interactive stage selector and dual-axis visualization of registrations and cohort conversion.

### Key Findings and Recommendations

- The displayed cohort trial conversion is approximately 19–26% across January–May 2023.
- Average time to trial is approximately five days for January–April cohorts and eight days for May.
- May has a very small registration cohort; its results require caution.
- Investigate onboarding friction and test interventions to accelerate trial activation.

### Limitations

Overall funnel ratios compare stage counts and are not independently validated sequential transition probabilities. Cohorts have unequal observation windows; time-to-stage averages describe observed completions only. The revised dashboard was opened and visually checked by the author. Independent numerical reconciliation was not performed.

---

## RU — Описание проекта

### Бизнес-задача

Оценить активацию пользователей, сравнить когорты регистрации и выявить возможности сокращения времени до начала пробного периода и первой оплаты.

### Основные показатели

| Метрика | Значение |
|---|---:|
| Зарегистрированные пользователи | 8 460 |
| Пользователи пробного периода | 1 948 |
| Платящие пользователи | 577 |
| Пробный период / регистрация | 23,03% |
| Оплата / пробный период | 29,62% |
| Оплата / регистрация | 6,82% |

### Методология

- Воронка из трёх этапов с подсчётом уникальных пользователей.
- Когорты по месяцу первой регистрации.
- Когортная конверсия: зарегистрированные пользователи с первым наблюдаемым началом пробного периода не раньше регистрации / зарегистрированные пользователи той же когорты.
- Время до выбранного этапа по первым наблюдаемым датам событий; отрицательные интервалы исключены, среднее число дней отображается целым числом.
- Интерактивный выбор этапа и график регистрации и когортной конверсии с двойной осью.

### Выводы и рекомендации

- Отображаемая когортная конверсия в пробный период составляет приблизительно 19–26% за январь–май 2023 года.
- Среднее время до пробного периода составляет около пяти дней для январской–апрельской когорт и восьми дней для майской.
- Майская когорта очень мала, поэтому её результаты требуют осторожной интерпретации.
- Рекомендуется исследовать препятствия при онбординге и тестировать гипотезы ускорения активации.

### Ограничения

Общие отношения численности этапов не являются независимо подтверждёнными вероятностями последовательных переходов. Когорты имеют неодинаковые периоды наблюдения; среднее время рассчитывается по наблюдаемым достижениям этапа. Автор проверил открытие и внешний вид исправленного дашборда. Независимый числовой пересчёт не проводился.

---

*Educational portfolio project by Iryna Vodolazska.*
