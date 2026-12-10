# 🏠 Module 2 — House Prices: предобработка данных и регрессия

**Автор:** Мальцев А.Т., группа АСОиУБз-23-2 (ЗФО), ТИУ (Тюменский индустриальный университет)  
**Дата:** 2026-12-10  
**Ноутбук с полным отчётом (14 разделов):** [notebook.ipynb](./notebook.ipynb)

## 📊 Результаты моделей (тестовая выборка)

| Модель | RMSE (log) | MAE (log) | R² (log) | RMSE ($) | Время обучения |
|--------|-----------:|----------:|---------:|---------:|---------------:|
| Linear Regression | 0.1303 | 0.0916 | 0.8993 | $22,063 | 0.0377 сек |
| Ridge (CV) | 0.1334 | 0.0894 | 0.8944 | $21,988 | 4.5885 сек |
| Lasso (CV) | 0.1234 | 0.0840 | 0.9097 | $19,806 | 0.7043 сек |
| ElasticNet (CV) | 0.1236 | 0.0843 | 0.9094 | $19,802 | 1.4839 сек |
| XGBoost (бонус) | 0.1257 | 0.0811 | 0.9063 | $19,565 | 0.9876 сек |

**Лучшая модель:** Lasso (CV)

## 🚀 Быстрый старт (инференс)

```python
import joblib
import requests
from io import BytesIO

BASE_URL = "https://raw.githubusercontent.com/t5ma/Tiu/main/module-2-house-prices"
model = joblib.load(BytesIO(requests.get(f"{BASE_URL}/models/lasso_model.pkl").content))
scaler = joblib.load(BytesIO(requests.get(f"{BASE_URL}/models/scaler.pkl").content))
features = requests.get(f"{BASE_URL}/models/feature_cols.json").json()
```

## 📁 Структура папки модуля

- `notebook.ipynb` — полный выполненный отчёт из 14 разделов
- `data/` — датасеты `train.csv`, `test.csv` и описание `house_prices_info.md`
- `models/` — обученные модели (`lr_model.pkl`, `ridge_model.pkl`, `lasso_model.pkl`, `enet_model.pkl`, `xgb_model.pkl`), `scaler.pkl`, `feature_cols.json`, `default_profile.json`, `metrics.json`
- `examples/` — графики (`eda_plots.png`, `predictions_scatter.png`, `residuals.png`, `feature_importance.png`)
- `requirements.txt` — зависимости модуля
