# Predicción de Abandono de Clientes - Beta Bank 🏦📉

Este proyecto tiene como objetivo desarrollar un modelo de machine learning para predecir si un cliente abandonará el banco **Beta Bank**, lo cual es fundamental para reducir la pérdida de clientes y optimizar las estrategias de retención.

## 🎯 Objetivo

Construir un modelo de clasificación para predecir la columna `Exited`, optimizando la métrica F1 Score. El modelo busca identificar clientes con riesgo de abandono.

## 🧪 Enfoque

Se siguió el siguiente proceso:

- Análisis exploratorio de datos (EDA)
- Limpieza de datos y codificación de variables categóricas
- División del conjunto de datos
- Aplicación de técnicas de balanceo de clases:
  - `class_weight='balanced'`
  - sobremuestreo manual
- Entrenamiento de modelos: 
  - Regresión Logística
  - Random Forest (con ajuste de hiperparámetros)
- Evaluación con F1 Score y AUC-ROC

## ✅ Resultados

- 📈 **Mejor modelo**: Random Forest optimizado
- 🎯 **F1 Score**: 0.59+
- 🔎 **AUC-ROC**: Alto, modelo confiable
- ✔️ Cumple con los criterios del proyecto

Este modelo puede ayudar al banco a aplicar estrategias de retención enfocadas en clientes con alta probabilidad de abandonar.

## 🛠️ Tecnologías y librerías

- Python
- pandas, NumPy
- scikit-learn
- Matplotlib, Seaborn
- Jupyter Notebook
