# 💳 Análisis de Riesgo Crediticio

Proyecto de machine learning para evaluar y clasificar el riesgo crediticio de clientes usando un modelo de Random Forest.

---

## 📁 Estructura del Proyecto

```
risk_credit/
│
├── financial_risk_assessment.csv          # Dataset original
├── financial_risk_assessment_cleaned.csv  # Dataset limpio (post-procesamiento)
├── clientes_para_aprobacion.csv           # Resultado final: 45 clientes aprobados
│
├── cleaning.ipynb                         # Notebook de limpieza de datos
├── EDA.ipynb                              # Análisis exploratorio (EDA)
├── model.ipynb                            # Entrenamiento y evaluación del modelo
│
├── insights.md                            # Insights estratégicos del análisis
├── reporte_eda.html                       # Reporte visual del EDA
└── README.md                              # Este archivo
```

---

## 🔄 Pipeline

```
Datos crudos
    ↓ cleaning.ipynb
Datos limpios
    ↓ EDA.ipynb
Análisis exploratorio + reporte HTML
    ↓ model.ipynb
Modelo entrenado → clientes_para_aprobacion.csv
```

---

## 🤖 Modelo

- **Algoritmo:** Random Forest Classifier (scikit-learn)
- **Split:** 80% entrenamiento / 20% prueba
- **Target:** Risk Rating (Low / Medium / High)
- **Criterio de aprobación:** Clientes con `Prob_Low > 0.70`
- **Resultado:** 45 candidatos aptos identificados

---

## 📊 Variables del Dataset

| Variable | Descripción |
|---|---|
| Age | Edad del cliente |
| Income | Ingresos anuales |
| Credit Score | Puntaje crediticio |
| Loan Amount | Monto solicitado |
| Years at Current Job | Antigüedad laboral |
| Debt-to-Income Ratio | Relación deuda/ingreso |
| Assets Value | Valor de activos |
| Number of Dependents | Número de dependientes |
| Previous Defaults | Defaults anteriores |
| Education Level | Nivel educativo |
| Loan Purpose | Propósito del préstamo |
| Employment Status | Situación laboral |
| Payment History | Historial de pagos |

---

## 🔑 Hallazgos Principales

1. **Credit Score** es el factor más determinante — clientes con puntaje < 620 tienen riesgo notablemente mayor.
2. **Nivel de ingresos** tiene correlación moderada con el riesgo — ingresos más altos tienden a menor riesgo.
3. **Edad** muestra un patrón: el grupo 35–45 años es el de menor riesgo; menores de 25 y mayores de 55 requieren revisión adicional.
4. **Educación** tiene impacto limitado — no debe usarse como filtro principal.
5. **Defaults anteriores** no penalizan linealmente en este dataset — combinar siempre con Credit Score.

---

## ⚙️ Requisitos

```bash
pip install pandas scikit-learn matplotlib seaborn
```

---

## 🚀 Cómo ejecutar

1. Ejecutar `cleaning.ipynb` para limpiar el dataset original.
2. Ejecutar `EDA.ipynb` para el análisis exploratorio.
3. Ejecutar `model.ipynb` para entrenar el modelo y generar `clientes_para_aprobacion.csv`.
