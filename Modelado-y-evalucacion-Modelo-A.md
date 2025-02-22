
# Modelado y Evaluación
## Modelos A - Autor: Mariana Lozano

# Decision Tree

### Evaluación del Modelo

Accuracy **0.7235**

| Clase | Precision | Recall | F1-Score | Soporte |
|-------|-----------|--------|----------|---------|
| **0** | 0.66      | 0.73   | 0.69     | 4844    |
| **1** | 0.78      | 0.72   | 0.75     | 6480    |
| **Accuracy** | - | - | **0.72** | 11324 |
| **Macro Avg** | 0.72 | 0.72 | 0.72 | 11324 |
| **Weighted Avg** | 0.73 | 0.72 | 0.72 | 11324 |

### Resultados:

El modelo alcanzó una precisión del **72.35%**, mostrando un desempeño equilibrado en la detección de noticias falsas y verdaderas. La clase de noticias verdaderas obtuvo una precisión del **66%** y un recall del **73%**, mientras que las noticias falsas lograron una precisión del **78%** y un recall del **72%**, indicando que el modelo clasifica mejor las noticias falsas pero aún presenta algunos falsos negativos. Aunque las métricas promedio reflejan un rendimiento aceptable, se podrían implementar mejoras como balanceo de datos, optimización de hiperparámetros, uso de modelos más avanzados como transformers y un preprocesamiento más robusto. 


## Random Forest

# Evaluacion de Random Forest
Random Forest Accuracy: 0.7749028611797951

| Metric      | Class 0 | Class 1 | Accuracy | Macro Avg | Weighted Avg |
|------------|---------|---------|----------|-----------|--------------|
| Precision  | 0.76    | 0.78    | 0.77     | 0.77      | 0.77         |
| Recall     | 0.68    | 0.84    |          | 0.76      | 0.77         |
| F1-Score   | 0.72    | 0.81    |          | 0.77      | 0.77         |
| Support    | 4844    | 6480    | 11324    | 11324     | 11324        |
