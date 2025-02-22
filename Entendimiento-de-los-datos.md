# Proceso de entendimiento de los datos para el todos los modelos
- [Modelo A (Mariana Lozano)](https://github.com/mlozanor/Proyecto1-BI/blob/main/Etapa%201/Modelo%20a/Modelo%20A.ipynb)
- [Modelo B (Catalina Alvarez)] ()
- [Modelo C (Isabella Lozano)] ()
## Enfoque analítico

Dimensión | Valor
-- | --
Categoría de análisis | Predictivo: El objetivo es predecir si una noticia es falsa o verdadera a partir de su contenido textual.
|Tipo y Tarea de Aprendizaje|El tipo de aprendizaje utilizado es **supervisado**, donde se entrenaron modelos de clasificación con un conjunto de datos etiquetado. La tarea de aprendizaje es la clasificación binaria, donde el objetivo es asignar una etiqueta (falsa o verdadera) a cada noticia.|
|Modelos propuestos|**1. Preprocesamiento de texto:** Tokenización, lematización, eliminación de stopwords y corrección de codificación. **2. Extracción de características**: TF-IDF (Term Frequency - Inverse Document Frequency) para la representación vectorial del texto. **3. Modelos de Machine Learning:** Árbol de Decisión, Random Forest **4. Métricas de evaluación:** Precisión, Recall, F1-score y Matriz de Confusión.|

## Calidad de los datos
Se evaluaron cuatro dimensiones clave para garantizar la calidad de los datos:

**1.  Completitud:**
> - Se identificaron 16 valores nulos en la variable "Título", lo que afecta la calidad de los datos.
> - Para mitigar este problema, se eliminaron o imputaron los valores nulos según la relevancia de los registros afectados.

**2. Validez**
> - Se detectó un problema de codificación en los textos, donde caracteres con tilde fueron reemplazados por símbolos no válidos (ejemplo: "Ã¡" en lugar de "á").

> - Se aplicó una función de corrección para normalizar estos caracteres.

**3. Unicidad**

> - Se encontró que 445 registros eran duplicados dentro del dataset.

> - Se eliminaron los registros duplicados para evitar sesgos en el modelo.

**4. Consistencia**

> -  La columna "ID" no era completamente única, lo que indicaba posibles inconsistencias en la identificación de registros.

> - Se realizó una revisión manual y automática para validar la integridad de los identificadores.


## Perfilamiento de los datos

Se aprovecha el paquete ydata-profiling [Reporte](https://github.com/mlozanor/Proyecto1-BI/blob/main/Etapa%201/Modelo%20a/fake_news_profile_report.html) para hacer un perfilamiento detallado del dataset. A partir de este reporte se destacan las siguientes conclusiones:

Variables: 5
Observaciones: 57063

Se observa con ayuda del wordcloud que las palabras mas frecuentes en el dataset son stopwords que podrían ser eliminadas en el paso de procesamiento de datos.

## **Palabras más comúnes para los titulos:**
![image](https://github.com/user-attachments/assets/6c2c304a-24c2-440c-8505-b332b385f402)

## **Palabras más comúnes para los Descripciones:**
![image](https://github.com/user-attachments/assets/f777df05-9143-4ae7-a39a-533bb37b4998)

## **Frecuencias de las variables categóricas**

Categoría | Count | Frecuencia %
-- | -- | --
|1|33158|58.1%|
|0|23905 | 41.9%|


## Preprocesamiento de los datos

Se aplicaron varias transformaciones a los datos textuales para mejorar la calidad del modelo de clasificación.

**1. Eliminación de Caracteres Especiales**

> - Se removieron signos de puntuación y caracteres no alfanuméricos.

**2. Conversión a Minúsculas**

> - Se transformó todo el texto a minúsculas para evitar problemas de diferenciación entre palabras similares.

**3. Eliminación de Stopwords**

> - Se eliminaron palabras irrelevantes (stopwords) para reducir el ruido en el modelo.

**4. Tokenización**

> - Se descompusieron los textos en palabras individuales para facilitar el análisis y procesamiento.

**5. Lematización y Stemming**

> - Se aplicó lematización para convertir las palabras a su forma base y mejorar la representación semántica.

**6. Corrección de Codificación**

- Se aplicó una función para corregir errores de codificación en caracteres con tilde y ñ.