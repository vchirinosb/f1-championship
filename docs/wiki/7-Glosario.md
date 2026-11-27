# 7. Glosario

Definiciones breves de los términos técnicos usados en el proyecto, en orden alfabético. Los algoritmos y las
métricas se explican con más detalle en [Conceptos de machine learning](2-Marco-teorico#conceptos-de-machine-learning).

| Término | Definición |
|---|---|
| **Alias champion** | Etiqueta del Model Registry de MLflow que apunta a la versión del modelo en uso; la API carga siempre la versión con este alias. |
| **API REST** | Interfaz que expone funciones por HTTP en rutas (endpoints) y responde en JSON; en el proyecto, la API Flask del puerto 5001. |
| **Bagging** | Técnica de ensamble que entrena muchos modelos con muestras al azar (con reemplazo) de los datos y promedia sus predicciones para reducir la varianza; es la base de Random Forest. |
| **Boosting** | Técnica de ensamble que entrena árboles pequeños en secuencia: cada uno corrige los errores del conjunto anterior. HistGradientBoosting es la versión de scikit-learn usada en el proyecto. |
| **Centroide** | Punto medio de un grupo en K-Means: la media de las variables de sus integrantes. |
| **Clase desbalanceada** | Situación en que una clase es mucho menos frecuente que la otra; aquí solo el 14.1 % de las participaciones termina en el podio. |
| **Clave foránea (FK)** | Columna que apunta a la clave primaria de otra tabla y relaciona ambas tablas. |
| **Clave primaria (PK)** | Columna que identifica de forma única cada fila de una tabla. |
| **Clustering** | Aprendizaje no supervisado que agrupa observaciones parecidas sin conocer etiquetas previas. |
| **Coeficiente de silueta** | Medida de -1 a 1 de qué tan cerca está cada punto de su grupo frente al grupo vecino; más alto indica grupos mejor separados. |
| **Cuantización** | Reducción de la precisión numérica de los pesos de un modelo (por ejemplo, a 4 bits) para que ocupe menos memoria; llama3.2:3b usa Q4_K_M y pesa 2 GB. |
| **Dataset final** | Tabla f1_dataset_final.csv del notebook 02: una fila por piloto y carrera, 25 146 filas y 39 columnas. |
| **DBSCAN** | Algoritmo de clustering por densidad: forma grupos con las regiones densas y marca como ruido los puntos aislados; no necesita fijar k. En el proyecto se usó para buscar pilotos atípicos. |
| **Estandarización** | Transformación de cada variable a media 0 y desviación estándar 1 (StandardScaler) para que todas pesen igual en las distancias. |
| **F1 (métrica)** | Media armónica de la precisión y el recall: 2·P·R / (P + R). Solo es alta si ambas lo son; depende del umbral elegido. |
| **Few-shot** | Técnica de prompt que incluye algunos ejemplos resueltos (pregunta y SQL) para guiar al LLM. |
| **Fuga de información** | Uso, al entrenar, de datos que no estarían disponibles al momento de predecir; produce métricas engañosamente altas. |
| **GMM** | Modelo de mezcla gaussiana: supone que los datos vienen de k distribuciones normales y asigna a cada punto una probabilidad de pertenecer a cada grupo. |
| **Importancia por permutación** | Caída de una métrica (aquí, PR-AUC) al desordenar al azar los valores de una variable; mide cuánto depende el modelo de ella. |
| **Imputación** | Reemplazo de los valores nulos por un valor calculado, como la mediana (SimpleImputer). |
| **Inercia** | Suma de las distancias al cuadrado de cada punto a su centroide; K-Means la minimiza. |
| **K-Means** | Algoritmo de clustering que divide los datos en k grupos asignando cada punto al centroide más cercano y recalculando los centroides hasta que no cambian. |
| **Línea base** | Regla simple que sirve de referencia para medir la mejora de un modelo; aquí, «si sale entre los 3 primeros, sube al podio». |
| **LLM** | Modelo grande de lenguaje (Large Language Model): red neuronal entrenada con mucho texto que entiende y genera lenguaje natural. |
| **Matriz de confusión** | Tabla que cruza la clase real con la predicha: verdaderos y falsos positivos, verdaderos y falsos negativos. |
| **Método del codo** | Gráfico de la inercia según k; el «codo» donde deja de bajar rápido sugiere un número de grupos razonable. |
| **MLflow** | Plataforma que registra parámetros, métricas y modelos de cada ejecución y versiona los modelos en un Model Registry. |
| **Outlier (valor atípico)** | Observación muy alejada del resto; puede ser un error o un caso real extremo. |
| **Partición temporal** | División de los datos por fecha: se entrena con el pasado y se evalúa con temporadas posteriores, como se usaría el modelo en la realidad. |
| **PCA** | Análisis de componentes principales: resume muchas variables en pocas componentes que conservan la mayor varianza; se usó para dibujar los grupos en dos dimensiones. |
| **Pipeline** | Cadena de pasos de preprocesamiento y un modelo que se entrena y se aplica como una sola pieza. |
| **PR-AUC** | Área bajo la curva precisión-recall para todos los umbrales; el azar obtiene la proporción de positivos (0.14 a 0.15 aquí), por eso es exigente con clases desbalanceadas. |
| **Precisión** | De todas las predicciones positivas, proporción que es correcta: VP / (VP + FP). |
| **Random Forest** | Ensamble de muchos árboles de decisión entrenados con muestras y variables al azar; promedia sus probabilidades, lo que reduce el sobreajuste de un árbol individual. |
| **Recall (sensibilidad)** | De todos los casos positivos reales, proporción que el modelo detecta: VP / (VP + FN). |
| **Regresión logística** | Modelo lineal que estima la probabilidad de una clase a partir de una combinación ponderada de las variables. |
| **ROC-AUC** | Área bajo la curva ROC (tasa de verdaderos positivos frente a falsos positivos); 0.5 es el azar y 1 la separación perfecta. |
| **Sobreajuste** | Cuando un modelo memoriza los datos de entrenamiento y generaliza mal a datos nuevos. |
| **Texto-a-SQL** | Estrategia en la que el LLM escribe una consulta SQL a partir de una pregunta en lenguaje natural. |
| **Tool calling** | Capacidad del LLM de elegir una función de una lista y devolver sus argumentos en JSON. |
| **Umbral de decisión** | Probabilidad a partir de la cual se predice la clase positiva; aquí 0.77, elegido por F1 en validación. |
| **Variables pre-carrera** | Variables que solo usan información conocida antes de la carrera (salida, puntos, forma reciente); son las entradas del clasificador. |
| **Vista (SQL)** | Consulta guardada que se usa como una tabla; por ejemplo v_race_results y v_race_winners. |
| **Ward** | Clustering jerárquico aglomerativo: une en cada paso los dos grupos cuya fusión aumenta menos la varianza interna; el resultado se dibuja como un dendrograma. |
