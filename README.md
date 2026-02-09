# 🏠 House Prices: Advanced Regression Techniques

Este repositorio contiene mi solución para la competición de Kaggle "House Prices - Advanced Regression Techniques". El objetivo es predecir el precio final de las viviendas en Ames, Iowa, utilizando 79 variables explicativas.

## 🚀 Logros Principales
* **Puntuación RMSE:** 0.12703 (Validación).
* **Modelos Utilizados:** Ensemble de Regresión Ridge y XGBoost.
* **Feature Engineering:** Mapeo de calidades manual, tratamiento de nulos por lógica de negocio y transformación logarítmica.

## 🛠️ Metodología

### 1. Preprocesamiento y Limpieza
* **Tratamiento de Nulos:** Se identificaron columnas donde los nulos significaban "Ausencia de la característica" (ej. `PoolQC`, `GarageType`) y se imputaron con categorías como 'None'.
* **Alineación de Datos:** Se implementó una función robusta para asegurar que el dataset de Test tuviera exactamente las mismas 198 columnas que el de Train tras el One-Hot Encoding.

### 2. Ingeniería de Características
* Se transformaron variables categóricas ordinales (como `ExterQual`, `KitchenQual`) en valores numéricos proporcionales para capturar la jerarquía de calidad.
* Se aplicó `np.log1p` a la variable objetivo `SalePrice` para normalizar su distribución y mejorar la convergencia de los modelos.

### 3. Modelado (Ensemble)
Se optó por un **Ensemble Ponderado**:
* **Ridge Regression (70%):** Aporta estabilidad y previene el sobreajuste ante la alta dimensionalidad (198 columnas).
* **XGBoost (30%):** Captura relaciones no lineales y patrones complejos que los modelos lineales omiten.

## 📦 Requisitos
Para ejecutar este notebook, necesitarás:
- Python 3.12+
- Pandas, Numpy, Scikit-learn, XGBoost, Seaborn, Matplotlib.

---
**Autor:** Francisco J. Moya Cañete
