# 🚢 Module 1 — Titanic: EDA и бинарная классификация

**Автор:** Мальцев А.Т., группа АСОиУБз-23-2 (ЗФО), ТИУ (Тюменский индустриальный университет)  
**Дата:** 2026-12-10  
**Ноутбук с полным отчётом (14 разделов):** [notebook.ipynb](./notebook.ipynb)

## 📊 Результаты моделей (тестовая выборка)

| Модель | Accuracy | Precision | Recall | F1-score | ROC-AUC | Время обучения |
|--------|---------:|----------:|-------:|---------:|--------:|---------------:|
| Logistic Regression | 0.8045 | 0.7833 | 0.6812 | 0.7287 | 0.8486 | 0.0040 сек |
| Decision Tree | 0.7821 | 0.7419 | 0.6667 | 0.7023 | 0.8132 | 0.0027 сек |
| **Random Forest (GridSearchCV)** | **0.8045** | **0.8400** | **0.6087** | **0.7059** | **0.8496** | 7.8563 сек |

## 🚀 Быстрый старт (инференс)

```python
import joblib
import requests
from io import BytesIO

BASE_URL = "https://raw.githubusercontent.com/t5ma/Tiu/main/module-1-titanic"
model = joblib.load(BytesIO(requests.get(f"{BASE_URL}/models/lr_model.pkl").content))
scaler = joblib.load(BytesIO(requests.get(f"{BASE_URL}/models/scaler.pkl").content))
features = requests.get(f"{BASE_URL}/models/feature_cols.json").json()
```

## 📁 Структура папки модуля

- `notebook.ipynb` — полный выполненный отчёт из 14 разделов
- `data/` — датасеты `train.csv`, `test.csv` и описание `titanic_info.md`
- `models/` — обученные модели (`lr_model.pkl`, `dt_model.pkl`, `rf_model.pkl`), `scaler.pkl`, `le_sex.pkl`, `feature_cols.json`, `metrics.json`
- `examples/` — сохранённые графики (`eda_plots.png`, `confusion_matrices.png`, `roc_curves.png`, `feature_importance.png`)
- `requirements.txt` — список зависимостей модуля
