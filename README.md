# 🎓 ML Course — Портфолио проектов

**Студент:** Мальцев Артем Тимофеевич  
**Университет:** ТИУ (Тюменский индустриальный университет)  
**Группа:** АСОиУБз-23-2 (ЗФО)  
**Дисциплина:** Машинное обучение и искусственный интеллект (продвинутый уровень)  
**Учебный год:** 2025/2026

---

## 📚 Модули курса

| # | Модуль | Тема | Датасет | Статус | Ссылка |
|---|--------|------|---------|--------|--------|
| 1 | `module-1-titanic` | Введение в Data Science, EDA и бинарная классификация | Titanic | ✅ Готово | [Открыть](./module-1-titanic/) |
| 2 | `module-2-house-prices` | Предобработка данных и регрессия | House Prices | ✅ Готово | [Открыть](./module-2-house-prices/) |
| 3 | `module-3-churn` | Ансамблевые методы, Optuna и SHAP | Telco Customer Churn | ✅ Готово | [Открыть](./module-3-churn/) |
| 4 | `module-4-features` | Инженерия признаков | Online Shoppers | ⏳ Ожидается | — |
| 5 | `module-5-timeseries` | Временные ряды и прогнозирование | Electricity Load | ⏳ Ожидается | — |
| 6 | `module-6-neural` | Нейросетевые архитектуры | — | ⏳ Ожидается | — |
| 7 | `module-7-mlops` | MLOps и деплой | — | ⏳ Ожидается | — |

---

## 📊 Сводная таблица результатов

| Модуль | Лучшая модель | Основная метрика | Дополнительные метрики | Дата сдачи |
|--------|---------------|------------------|------------------------|------------|
| **Модуль 1** | Random Forest (GridSearchCV) / Logistic Regression | **ROC-AUC = 0.8496** (LR: 0.8486) | Accuracy = 0.8045, F1 = 0.7287 (LR) | 2026-12-10 |
| **Модуль 2** | Lasso (GridSearchCV) | **R² = 0.9097** | RMSE (log) = 0.1234, RMSE = \$19 806 | 2026-12-10 |
| **Модуль 3** | LightGBM (Optuna, 30 trials) | **ROC-AUC = 0.8471** (CV: 0.8493) | Recall = 0.8075, F1 = 0.6233 | 2026-12-10 |

---

## 📁 Структура репозитория

```text
Tiu/
├── README.md                        # Общее описание курса и сводная таблица результатов
├── .gitignore                       # Исключение кэша, чекпоинтов и временных файлов
├── module-1-titanic/                # Модуль 1: EDA и бинарная классификация (Titanic)
│   ├── README.md
│   ├── notebook.ipynb               # Полный выполненный отчёт (14 разделов)
│   ├── data/                        # train.csv, test.csv, titanic_info.md
│   ├── models/                      # lr_model.pkl, dt_model.pkl, rf_model.pkl, scaler.pkl, le_sex.pkl, *.json
│   ├── examples/                    # eda_plots.png, confusion_matrices.png, roc_curves.png, feature_importance.png
│   └── requirements.txt
├── module-2-house-prices/           # Модуль 2: Предобработка и регрессия (House Prices)
│   ├── README.md
│   ├── notebook.ipynb               # Полный выполненный отчёт (14 разделов)
│   ├── data/                        # train.csv, test.csv, house_prices_info.md
│   ├── models/                      # lr/ridge/lasso/enet/xgb_model.pkl, scaler.pkl, *.json
│   ├── examples/                    # eda_plots.png, predictions_scatter.png, residuals.png, feature_importance.png
│   └── requirements.txt
└── module-3-churn/                  # Модуль 3: Ансамблевые методы + Optuna + SHAP (Customer Churn)
    ├── README.md
    ├── notebook.ipynb               # Полный выполненный отчёт (14 разделов)
    ├── data/                        # telco_churn.csv, churn_info.md
    ├── models/                      # rf/xgb/lgbm/cat/best/stacking_model.pkl, scaler.pkl, label_encoders.pkl, *.json
    ├── examples/                    # eda_plots.png, confusion_matrix.png, roc_curves.png, feature_importance.png, shap_*.png
    └── requirements.txt
```

---

## 🚀 Инструкция по публикации на GitHub

1. Переименуйте папку `Tiu` в `Tiu` (латиницей, например `ml-course-maltsev`).
2. Создайте **публичный** репозиторий `Tiu` на [github.com/new](https://github.com/new).
3. Выполните публикацию из корня папки:

```bash
git init
git branch -M main
git add README.md .gitignore
git commit -m "Init ML course repository structure"
git add module-1-titanic/
git commit -m "Module 1: Add Titanic EDA, trained LR/DT/RF models and notebook"
git add module-2-house-prices/
git commit -m "Module 2: Add House Prices preprocessing, regression models and notebook"
git add module-3-churn/
git commit -m "Module 3: Add Customer Churn ensembles, Optuna tuning, SHAP and notebook"
git remote add origin https://github.com/t5ma/Tiu.git
git push -u origin main
```
