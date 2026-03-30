# Análisis de Riesgo Crediticio: Insights Estratégicos

**Reporte**  
**Promt Rol:** Senior Credit Risk & Business Intelligence Strategy Expert  
**Fecha:** Marzo 2026  
**Fuente:** Dataset de 45 clientes (clientes_para_aprobacion.csv)  

### Resumen Ejecutivo

Analizamos **45 clientes** del dataset.  
El **riesgo crediticio** se mide con **Prob_High** (probabilidad de alto riesgo).  

- **Promedio de riesgo:** 7.6%  
- **Mediana de riesgo:** 8%  

A continuación, los hallazgos más importantes de forma **clara y directa**, con recomendaciones accionables.

### 1. Credit Score: El factor más importante

**Lo que muestran los datos:**

| Rango de Credit Score | Número de clientes | Riesgo promedio (Prob_High) |
|-----------------------|--------------------|-----------------------------|
| Menos de 620          | 4                  | **11.0%**                   |
| 620 - 680             | 9                  | 7.89%                       |
| 680 - 720             | 16                 | 7.19%                       |
| 720 - 760             | 9                  | 7.11%                       |
| 760 o más             | 7                  | **6.86%**                   |

**Conclusión:**  
Mientras más alto es el Credit Score, menor es el riesgo. Los clientes con puntaje bajo (<620) tienen mucho más riesgo.

**Recomendación práctica:**
- **Rechazo o revisión manual** para Credit Score **menor a 620**.
- **Aprobación rápida** y mejores condiciones (mayor monto o mejor tasa) para **720 o más**.
- El grupo 680-720 es ideal para generar volumen con riesgo controlado.

### 2. Nivel de Ingresos

**Lo que muestran los datos (divididos en 3 grupos iguales):**

| Nivel de Ingresos | Número de clientes | Riesgo promedio |
|-------------------|--------------------|-----------------|
| Bajos             | 15                 | **8.53%**       |
| Medios            | 15                 | 7.27%           |
| Altos             | 15                 | **7.00%**       |

**Conclusión:**  
A mayor ingreso, el riesgo baja un poco. Los clientes con ingresos altos son ligeramente más seguros.

**Recomendación práctica:**
- Aprobar más fácil y rápido a clientes con **ingresos medios y altos**.
- Prestar más atención a los de **ingresos bajos** (revisar otros datos).

### 3. Nivel de Educación (Título Universitario)

**Lo que muestran los datos:**

| Nivel Educativo     | Número de clientes | Riesgo promedio |
|---------------------|--------------------|-----------------|
| High School         | 13                 | 7.38%           |
| Bachelor's          | 14                 | 7.86%           |
| Master's            | 11                 | **6.18%**       |
| PhD                 | 7                  | **9.71%**       |

**Conclusión:**  
Tener título universitario **no reduce significativamente** el riesgo. El Master's es el mejor grupo, pero el PhD sale más riesgoso. La diferencia general es pequeña.

**Recomendación práctica:**  
**No usar** “tener título universitario” como criterio principal para aprobar o rechazar préstamos.  
Solo dar un trato ligeramente mejor a quienes tienen **Master’s**.

### 4. Edad del Cliente

**Lo que muestran los datos:**

| Grupo de Edad     | Número de clientes | Riesgo promedio |
|-------------------|--------------------|-----------------|
| Menos de 25       | 5                  | 8.20%           |
| 25 - 35           | 11                 | 8.00%           |
| 35 - 45           | 16                 | **6.88%**       |
| 45 - 55           | 10                 | 7.10%           |
| 55 o más          | 3                  | **10.67%**      |

**Conclusión:**  
Los clientes entre **35 y 45 años** tienen el menor riesgo. Los más jóvenes y los mayores de 55 tienen más riesgo.

**Recomendación práctica:**
- Prestar más atención (revisión adicional) a clientes **menores de 25** y **mayores de 55**.
- Enfocar campañas de captación en el grupo de **35-45 años** (es el más estable y numeroso).

### 5. Defaults Anteriores (Previous Defaults)

**Lo que muestran los datos (sorprendente):**

| Defaults Anteriores | Número de clientes | Riesgo promedio |
|---------------------|--------------------|-----------------|
| 0                   | 18                 | 7.89%           |
| 1                   | 6                  | 8.50%           |
| 2                   | 7                  | 8.00%           |
| 3                   | 10                 | 6.80%           |
| 4                   | 4                  | **6.25%**       |

**Conclusión:**  
En este grupo de clientes, tener más defaults **no aumenta** el riesgo (incluso tiende a bajar un poco).

**Recomendación práctica:**  
No penalizar automáticamente por tener defaults anteriores. Siempre combinar con el **Credit Score**.

### Resumen de Recomendaciones Principales

| Factor                  | Importancia | Recomendación clave                              |
|-------------------------|-------------|--------------------------------------------------|
| Credit Score            | Alta        | Regla principal de aprobación/rechazo            |
| Nivel de Ingresos       | Media       | Aprobar más fácil a ingresos medios y altos      |
| Educación               | Baja        | No usarlo como filtro principal                  |
| Edad                    | Media       | Cuidado con <25 y >55 años                       |
| Defaults Anteriores     | Baja        | No penalizar solo por esta variable              |


**Fin del reporte**