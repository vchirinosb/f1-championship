# 2. Marco teórico

Esta sección describe las tecnologías y librerías usadas en el proyecto y para qué se usó cada una, y explica los
conceptos de machine learning en los que se basan los modelos. Las versiones exactas están en `requirements.txt`; todo
se ejecuta con Python 3.13.

## Jupyter Lab

Jupyter Lab es el entorno web del proyecto Jupyter para trabajar con *notebooks*: documentos que mezclan celdas de
código, sus resultados (tablas y gráficos) y texto en Markdown (Kluyver et al., 2016; Project Jupyter, s. f.). Permite
ejecutar un análisis paso a paso y dejar escrita la interpretación junto a cada resultado.

**En el proyecto:** los cinco notebooks (`01` a `05`) se desarrollaron y se entregan ejecutados en Jupyter Lab, con
sus salidas visibles en GitHub. También se pueden ejecutar desde la terminal con `jupyter nbconvert`.

## Pandas

Pandas es la librería de Python para manipular datos tabulares (McKinney, 2010; pandas development team, s. f.). Su
estructura central, el `DataFrame`, es una tabla con columnas de distinto tipo sobre la que se filtra, agrupa, une y
resume. Se apoya en **NumPy**, la librería de arreglos numéricos de Python (NumPy Developers, s. f.).

**En el proyecto:** lee las dos fuentes de datos (`pd.read_sql` para la base de datos y `pd.read_csv` para los CSV),
analiza las columnas (`dtypes`, `isna`, `describe`, `value_counts`), limpia los datos, une los tiempos por vuelta con
los resultados (`merge`) y calcula las variables de los modelos con operaciones por grupo (`groupby`, `shift`,
`rolling`).

## SQLite y SQL

SQL (*Structured Query Language*) es el lenguaje estándar para definir y consultar bases de datos relacionales, donde
los datos se guardan en tablas relacionadas por **claves primarias** (identifican cada fila) y **claves foráneas**
(apuntan a una fila de otra tabla). Una **vista** es una consulta guardada que se usa como si fuera una tabla.

SQLite es un motor de base de datos relacional que no necesita servidor: toda la base de datos es un único archivo
(SQLite, s. f.). Es adecuado para un volumen como el de este proyecto y se puede versionar en GitHub junto con el
código.

**En el proyecto:** `sql/schema.sql` crea las 12 tablas con sus claves e índices, `sql/views.sql` define las vistas
`v_race_results` y `v_race_winners`, y `sql/queries.sql` reúne consultas de ejemplo. El script
`scripts/build_database.py` construye `data/f1.db` a partir de los CSV.

## SQLAlchemy

SQLAlchemy es la librería de Python para trabajar con bases de datos relacionales. Ofrece un *engine* que administra
las conexiones y permite ejecutar SQL con parámetros, de modo que los valores nunca se concatenan en el texto de la
consulta (SQLAlchemy, s. f.).

**En el proyecto:** `src/f1/db.py` crea un *engine* de **solo lectura** sobre `data/f1.db`. Lo usan los notebooks, la
API y el asistente LLM: ninguno puede modificar la base de datos, ni siquiera con una consulta generada por el modelo.

## Matplotlib

Matplotlib es la librería de gráficos estáticos más usada en Python (Hunter, 2007). Permite controlar cada elemento de
la figura (ejes, colores, anotaciones) y exportarla como imagen (Matplotlib Development Team, s. f.).

**En el proyecto:** gráficos para el informe como las victorias por escudería y década, el mapa de circuitos, la
duración de las paradas por año, la probabilidad de victoria según la posición de salida, la matriz de confusión y las
curvas ROC y precisión-recall del clasificador.

## Bokeh

Bokeh es una librería de gráficos **interactivos** para el navegador: permite acercar, desplazarse y ver el detalle de
cada punto al pasar el cursor (`HoverTool`) (Bokeh Development Team, s. f.). Con **Playwright**, que controla un
navegador sin interfaz, los gráficos se exportan como PNG (Microsoft, s. f.).

**En el proyecto:** histogramas, la evolución del campeonato 2021, el ritmo vuelta a vuelta de Abu Dhabi 2021 y los
gráficos de los grupos del clustering. La función `render` de `src/f1/plots.py` muestra el gráfico y lo guarda en
`images/`: con `INTERACTIVE = False` muestra el PNG, visible en GitHub y en esta wiki.

## scikit-learn

scikit-learn es la librería de machine learning de Python (Pedregosa et al., 2011; scikit-learn developers, s. f.).
Ofrece algoritmos de clasificación, regresión y clustering con una interfaz común (`fit`, `predict`) y herramientas de
preprocesamiento, métricas y `Pipeline` (una cadena de transformaciones y un modelo que se entrena y aplica como una
sola pieza).

**En el proyecto:**

- **Clustering:** K-Means agrupa a los pilotos asignando cada uno al centro más cercano. Se comparó con el clustering
  jerárquico (Ward) y con un modelo de mezcla gaussiana (GMM). El número de grupos se eligió con el **método del codo**
  (inercia) y el **coeficiente de silueta**, que mide de -1 a 1 qué tan separado está cada punto de los otros grupos
  (Rousseeuw, 1987). DBSCAN se usó para buscar pilotos atípicos.
- **Clasificación:** regresión logística, Random Forest (muchos árboles de decisión entrenados con muestras distintas;
  Breiman, 2001) y HistGradientBoosting, evaluados con ROC-AUC, PR-AUC, F1, recall y precisión, y con la importancia de
  variables por permutación.
- **Preprocesamiento:** imputación de nulos (`SimpleImputer`), estandarización (`StandardScaler`) y escala logarítmica,
  siempre dentro de un `Pipeline`.

Los modelos se guardan con **skops**, un formato para modelos de scikit-learn que se puede inspeccionar antes de
cargarlo (skops developers, s. f.).

## Conceptos de machine learning

Esta sección explica los algoritmos y las métricas que se usan en los notebooks 03 y 04. Las definiciones breves de
todos los términos están en el [Glosario](7-Glosario).

### Algoritmos de clustering

El clustering es aprendizaje **no supervisado**: agrupa observaciones parecidas sin conocer una etiqueta previa. En el
proyecto cada observación es un piloto descrito por 7 variables estandarizadas.

- **K-Means.** Elige k puntos centrales (*centroides*), asigna cada piloto al centroide más cercano y recalcula cada
  centroide como la media de sus pilotos; repite hasta que las asignaciones no cambian. Minimiza la **inercia**, la
  suma de las distancias al cuadrado de cada punto a su centroide. Necesita fijar k y variables en la misma escala, y
  supone grupos más o menos esféricos. Su ventaja práctica es que asigna un piloto nuevo al centroide más cercano.
- **Clustering jerárquico (Ward).** Empieza con cada piloto como un grupo y en cada paso une los dos grupos cuya
  fusión aumenta menos la varianza interna. El resultado es un árbol (*dendrograma*) que se corta en k grupos. No
  depende de una inicialización al azar, pero no tiene un método para asignar observaciones nuevas.
- **Modelo de mezcla gaussiana (GMM).** Supone que los datos provienen de k distribuciones normales y estima sus
  medias, covarianzas y pesos con el algoritmo EM. Da una probabilidad de pertenecer a cada grupo (asignación suave),
  pero necesita muchos datos para estimar las covarianzas: con 251 pilotos y 7 variables resultó inestable.
- **DBSCAN.** Define los grupos como regiones densas: un punto es *núcleo* si tiene al menos `min_samples` vecinos a
  una distancia menor que `eps`; los puntos que no alcanzan ninguna región densa se marcan como ruido (`-1`). No
  necesita k. En el proyecto (`eps = 1.5`, `min_samples = 5`) se usó solo para buscar pilotos atípicos.

Para elegir k y comparar algoritmos se usan el **método del codo** (la inercia según k) y el **coeficiente de
silueta**, que para cada punto compara la distancia media a su grupo con la distancia media al grupo vecino y va de -1
a 1. El **PCA** (análisis de componentes principales) resume las 7 variables en 2 para dibujar los grupos.

### Algoritmos de clasificación

La clasificación es aprendizaje **supervisado**: aprende a predecir una etiqueta conocida, aquí si el piloto termina en
el podio.

- **Regresión logística.** Estima la probabilidad con una combinación lineal de las variables transformada por la
  función logística. Es rápida e interpretable, pero solo representa relaciones lineales y necesita variables
  imputadas y estandarizadas.
- **Árbol de decisión.** Divide los datos con preguntas sucesivas (por ejemplo, ¿salió entre los 3 primeros?) hasta
  llegar a hojas con una proporción de podios. Captura relaciones no lineales, pero un árbol solo tiende al
  **sobreajuste**.
- **Random Forest** (Breiman, 2001). Entrena muchos árboles, cada uno con una muestra al azar de las filas
  (*bagging*) y un subconjunto al azar de variables en cada división (`max_features`), y promedia sus
  probabilidades. Promediar árboles distintos reduce la varianza; exigir hojas grandes (`min_samples_leaf`) evita
  memorizar casos raros.
- **Boosting (HistGradientBoosting).** Entrena árboles pequeños **en secuencia**: cada uno corrige los errores del
  conjunto anterior siguiendo el gradiente de la función de pérdida. La versión de scikit-learn agrupa los valores en
  histogramas, lo que la hace rápida, y admite valores nulos sin imputar. Suele ser muy precisa, pero es más sensible
  a sus hiperparámetros.

### Métricas de clasificación

Con un umbral de decisión, cada predicción cae en una celda de la **matriz de confusión**: verdadero positivo (VP),
falso positivo (FP), falso negativo (FN) o verdadero negativo (VN).

- **Precisión** = VP / (VP + FP): de los podios predichos, cuántos lo fueron.
- **Recall** = VP / (VP + FN): de los podios reales, cuántos encontró el modelo.
- **F1** = 2 · precisión · recall / (precisión + recall): media armónica de las dos; solo es alta si ambas lo son.
  Depende del umbral, por eso el umbral se eligió maximizando el F1 en validación.
- **ROC-AUC**: área bajo la curva ROC, que grafica la tasa de verdaderos positivos frente a la de falsos positivos para
  todos los umbrales. Vale 0.5 al azar y 1 con una separación perfecta. Con clases desbalanceadas es optimista: los
  muchos negativos mantienen baja la tasa de falsos positivos.
- **PR-AUC** (*average precision*): área bajo la curva precisión-recall para todos los umbrales. Al azar vale la
  proporción de positivos (0.14 a 0.15 aquí), así que mide mejor el desempeño en la clase minoritaria. Es la métrica
  con la que se eligió el modelo.

## MLflow

MLflow es una plataforma de código abierto para gestionar el ciclo de vida de los modelos de machine learning (MLflow
Project, s. f.; Zaharia et al., 2018). Registra cada **ejecución** (*run*) con sus parámetros, métricas y archivos,
permite agrupar ejecuciones en **experimentos** y compararlas en una interfaz web, y tiene un **Model Registry** que
versiona los modelos y les asigna **alias** (por ejemplo, `champion` para la versión en uso).

**En el proyecto:** un servidor local (puerto 9090) guarda tres experimentos: `f1-clustering`, `f1-podium` y `f1-llm`.
Cada comparación se registra como una ejecución padre con una ejecución hija por algoritmo o combinación. Los modelos
elegidos se registran como `f1-driver-clustering` y `f1-podium-classifier` con el alias `champion`, que es la versión
que carga la API.

## Flask

Flask es un *microframework* web para Python: con pocas líneas se define una aplicación y las rutas que responden a
cada URL (Pallets, s. f.). Es adecuado para construir APIs REST que devuelven JSON.

**En el proyecto:** `api/app.py` expone las consultas a la base de datos, las predicciones de los modelos de MLflow y
el asistente LLM en el puerto 5001 (`/health`, `/races`, `/winner`, `/drivers/<ref>/cluster`, `/predict/podium`,
`/ask`). Valida los parámetros y responde los errores en JSON con mensajes en español.

## Streamlit

Streamlit es un framework para construir aplicaciones web de datos escribiendo solo Python: cada script se convierte
en una página con controles (selectores, botones, formularios), tablas, gráficos y chat (Streamlit, s. f.).

**En el proyecto:** `app/` tiene una aplicación con cuatro páginas (Inicio, Explorar, Predicciones y Asistente) en el
puerto 8501. Consume la API con `requests`; nunca lee la base de datos ni los modelos directamente.

## Ollama

Ollama ejecuta modelos de lenguaje (LLM) en la propia computadora y los expone en una API local (puerto 11434), sin
enviar los datos a un servicio externo (Ollama, s. f.-a). Admite *tool calling*: el modelo recibe una lista de funciones
y responde cuál llamar y con qué parámetros.

**En el proyecto:** el asistente usa `llama3.2:3b`, un modelo de 3 200 millones de parámetros cuantizado a 4 bits
(2 GB) (Ollama, s. f.-b), con dos estrategias:

- **Herramientas SQL:** el modelo solo elige una función con una consulta fija (`race_winner`, `season_champion`,
  `driver_stats`) y extrae sus parámetros; la respuesta se arma con una plantilla, así que no puede contener datos
  inventados. Los nombres de pilotos y carreras se resuelven con **rapidfuzz**, que compara textos de forma aproximada
  (RapidFuzz, s. f.).
- **Texto-a-SQL:** para las preguntas que no encajan en ninguna herramienta, el modelo escribe la consulta SQL a partir
  del esquema de las vistas y de ejemplos. La consulta se valida (una sola sentencia `SELECT`) y se ejecuta con límite
  de filas y de tiempo sobre la conexión de solo lectura.

## Otras herramientas

- **requests:** cliente HTTP con el que Streamlit consume la API (Requests, s. f.).
- **pytest:** pruebas automáticas de la base de datos, las variables, MLflow, el asistente y la API (`tests/`)
  (pytest-dev, s. f.).
- **Git y GitHub:** control de versiones del código, los datos y esta wiki.
