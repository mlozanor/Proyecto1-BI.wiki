
# Modelado y Evaluación
# Modelos A - Autor: Mariana Lozano

## Decision Tree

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

El modelo Random Forest fue entrenado para clasificar noticias como verdaderas o falsas. Algunas métricas clave que se evaluaron fueron:

Precisión (Accuracy): Indica cuántas predicciones fueron correctas en general.
Matriz de Confusión: Muestra los verdaderos positivos, verdaderos negativos, falsos positivos y falsos negativos.
Reporte de Clasificación: Incluye precisión, recall y F1-score para cada clase.
Resultados esperados de las métricas
El código muestra que el modelo fue evaluado con accuracy_score() y classification_report(). De estos datos podemos analizar:

F1-score: Es clave porque mide un balance entre precisión y recall.
Recall: Nos dirá si el modelo está detectando correctamente las noticias falsas.
Precisión: Indica si las noticias marcadas como falsas realmente lo son.
Si los valores del F1-score son altos (cercanos a 1.0), significa que el modelo tiene un buen desempeño en la clasificación. Si son bajos (cercanos a 0.5 o menos), significa que se debe mejorar.
## TF-IDF
El modelo utiliza TF-IDF (Term Frequency - Inverse Document Frequency) para identificar qué palabras son más relevantes para la clasificación de noticias falsas.

Palabras clave más relevantes
El código extrae las palabras con mayor peso en la clasificación. Estas palabras pueden incluir términos relacionados con desinformación o con patrones de redacción característicos de noticias falsas.

Al analizar estas palabras, podemos determinar:

Qué términos son los más asociados con noticias falsas.
Si hay palabras engañosas que deben ser revisadas.
Cómo mejorar el modelo eliminando palabras irrelevantes.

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

# Modelos B - Autor: Catalina Alvarez
# Modelos C - Autor: Isabella Lozano