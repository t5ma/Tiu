# Описание датасета Telco Customer Churn

**Источник:** [Kaggle — Telco Customer Churn](https://www.kaggle.com/datasets/blastchar/telco-customer-churn) (IBM Sample Data Sets)  
**Тип задачи:** Бинарная классификация (прогнозирование оттока клиента телекоммуникационной компании: `Churn = Yes` — ушёл, `Churn = No` — остался).

## Структура файла

| Файл | Строк | Столбцов | Назначение |
|------|------:|---------:|------------|
| `telco_churn.csv` | 7043 | 21 | Полный датасет (19 признаков + `customerID` + целевая `Churn`) |

## Группы признаков

- **Демографические (4):** `gender`, `SeniorCitizen`, `Partner`, `Dependents`
- **Подключённые услуги (9):** `PhoneService`, `MultipleLines`, `InternetService`, `OnlineSecurity`, `OnlineBackup`, `DeviceProtection`, `TechSupport`, `StreamingTV`, `StreamingMovies`
- **Параметры аккаунта и платежей (6):** `tenure`, `Contract`, `PaperlessBilling`, `PaymentMethod`, `MonthlyCharges`, `TotalCharges`

## Описание ключевых столбцов

| Столбец | Тип | Описание | Пропуски |
|---------|-----|----------|---------:|
| `customerID` | `object` | Уникальный идентификатор клиента | 0.0% |
| `gender` | `object` | Пол клиента (`Male` / `Female`) | 0.0% |
| `SeniorCitizen` | `int64` (0/1) | Признак пенсионера | 0.0% |
| `tenure` | `int64` | Длительность обслуживания в компании (месяцев) | 0.0% |
| `Contract` | `object` | Тип контракта (`Month-to-month`, `One year`, `Two year`) | 0.0% |
| `InternetService` | `object` | Тип интернета (`DSL`, `Fiber optic`, `No`) | 0.0% |
| `MonthlyCharges` | `float64` | Ежемесячный платёж ($) | 0.0% |
| `TotalCharges` | `object` → `float64` | Общая сумма платежей (содержит 11 скрытых пустых строк) | ~0.16% |
| `Churn` | `object` (`Yes`/`No`) | **Целевая переменная**: ушёл ли клиент | 0.0% |

## Распределение целевой переменной `Churn`

- **No (остался, `0`):** 5 174 клиента (**73.46%**)
- **Yes (ушёл, `1`):** 1 869 клиентов (**26.54%**)
- **Дисбаланс классов:** умеренный (~2.77 : 1), учитывается при обучении через `class_weight='balanced'`, `scale_pos_weight` и `auto_class_weights='Balanced'`.
