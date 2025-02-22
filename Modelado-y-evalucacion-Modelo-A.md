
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
| Clase | Precision | Recall | F1-Score | Soporte |
|-------|-----------|--------|----------|---------|
| **0** | 0.76    | 0.68   | 0.72    | 4844    |
| **1** | 0.78      | 0.84  | 0.81    | 6480    |
| **Accuracy** | - | - | **0.77** | 11324 |
| **Macro Avg** | 0.77 | 0.76 | 0.77 | 11324 |
| **Weighted Avg** | 0.77| 0.77 | 0.77| 11324 |

matriz de confusion:

### **Label 1**
![image](https://github.com/user-attachments/assets/1f1c4b63-a5a7-41ae-b444-d47b92599962)


### **Label 0**
![image](https://github.com/user-attachments/assets/2d5aa51a-7dfd-4537-9ad6-188b1dc2b224)

