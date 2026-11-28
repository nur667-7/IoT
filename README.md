# IoT Predictive Maintenance — ML Classification

Проектное задание по дисциплине **IoT CS3-4-5** (`working with datasets by using ML`).  
**Студент:** Сайдуали Нурбек Жанибекұлы

## Содержимое репозитория
- `IoT_ML_Simple.ipynb` — Jupyter Notebook с полным анализом данных, визуализациями, обучением моделей (`LogisticRegression`, `RandomForestClassifier`) и матрицами ошибок.
- `IoT_ML_Report_Simple.docx` — итоговый отчёт в формате Word.
- `ai4i2020.csv` — датасет [AI4I 2020 Predictive Maintenance Dataset (UCI)](https://archive.ics.uci.edu/dataset/601/ai4i+2020+predictive+maintenance+dataset).
- `figures/` — графики, использованные в отчёте.

## Основные результаты (тестовая выборка 20%, n = 2000)
| Модель | Accuracy | Precision | Recall | F1-score |
| :--- | :---: | :---: | :---: | :---: |
| Logistic Regression | 0.8255 | 0.1425 | 0.8235 | 0.2430 |
| **Random Forest** | **0.9820** | **0.7500** | **0.7059** | **0.7273** |
