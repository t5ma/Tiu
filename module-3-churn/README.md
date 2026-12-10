# 📉 Module 3 — Customer Churn: ансамблевые методы

**Автор:** Мальцев А.Т., группа АСОиУБз-23-2 (ЗФО), ТИУ (Тюменский индустриальный университет)  
**Дата:** 2026-12-10  
**Ноутбук с полным отчётом (14 разделов):** [notebook.ipynb](./notebook.ipynb)

## 📊 Результаты моделей (тестовая выборка)

| Модель | Accuracy | Precision | Recall | F1-score | ROC-AUC | Время обучения |
|--------|---------:|----------:|-------:|---------:|--------:|---------------:|
| Random Forest | 0.7615 | 0.5358 | 0.7594 | 0.6283 | 0.8400 | 0.363 сек |
| XGBoost | 0.7594 | 0.5326 | 0.7647 | 0.6279 | 0.8399 | 0.257 сек |
| LightGBM | 0.7594 | 0.5332 | 0.7513 | 0.6238 | 0.8377 | 0.207 сек |
| CatBoost | 0.7615 | 0.5354 | 0.7674 | 0.6308 | 0.8435 | 1.007 сек |
| Stacking (бонус) | 0.8020 | 0.6401 | 0.5802 | 0.6087 | 0.8448 | 16.039 сек |
| **LightGBM (Optuna)** | **0.7410** | **0.5076** | **0.8075** | **0.6233** | **0.8471** | — |

## 🚀 Быстрый старт (инференс)

```python
import joblib
import requests
from io import BytesIO

BASE_URL = "https://raw.githubusercontent.com/t5ma/Tiu/main/module-3-churn"
model = joblib.load(BytesIO(requests.get(f"{BASE_URL}/models/best_model.pkl").content))
features = requests.get(f"{BASE_URL}/models/feature_cols.json").json()
```

## 📁 Структура папки модуля

- `notebook.ipynb` — полный выполненный отчёт из 14 разделов
- `data/` — датасет `telco_churn.csv` и описание `churn_info.md`
- `models/` — обученные модели (`rf_model.pkl`, `xgb_model.pkl`, `lgbm_model.pkl`, `cat_model.pkl`, `best_model.pkl`, `stacking_model.pkl`), `scaler.pkl`, `label_encoders.pkl`, `feature_cols.json`, `metrics.json`
- `examples/` — графики (`eda_plots.png`, `confusion_matrix.png`, `roc_curves.png`, `feature_importance.png`, `shap_summary.png`, `shap_waterfall.png`, `shap_dependence.png`)
- `requirements.txt` — список зависимостей модуля
