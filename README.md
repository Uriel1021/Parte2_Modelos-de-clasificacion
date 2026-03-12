# Parte2_Modelos-de-clasificacion
## Análisis de Datos y Clasificación de Requisitos

### Descripción del proyecto
Este proyecto realiza un análisis de datos sobre el conjunto **PROMISE Relabeled NICE**, con el objetivo de construir modelos de aprendizaje automático capaces de **clasificar requisitos como funcionales o no funcionales**. El flujo de trabajo incluye preparación de datos, selección de características, entrenamiento de modelos y evaluación de desempeño.

---

## Herramientas utilizadas

### Python
Lenguaje principal utilizado para el análisis y modelado de datos. Permite integrar procesamiento de datos, aprendizaje automático y visualización dentro de un mismo entorno reproducible.

### Pandas
Biblioteca utilizada para **manipulación y análisis de datos tabulares**. Se utilizó para:

- Cargar el dataset.
- Explorar la estructura de los datos.
- Preparar variables para el entrenamiento de modelos.

### NumPy
Utilizada para operaciones numéricas y manipulación eficiente de arreglos multidimensionales que sirven como base para los modelos de machine learning.

### Scikit-learn
Biblioteca de aprendizaje automático utilizada para construir y evaluar modelos de clasificación. Se emplearon principalmente:

- `DecisionTreeClassifier` para generar **árboles de decisión**.
- `CategoricalNB` para implementar **Naive Bayes categórico**.
- `train_test_split` para dividir los datos en **conjunto de entrenamiento (70%) y prueba (30%)**.
- `classification_report`, `accuracy_score` y `confusion_matrix` para **evaluar el desempeño de los modelos**.
- `mutual_info_classif` para realizar **selección de características basada en información mutua**.

### Matplotlib
Biblioteca utilizada para **visualización de resultados**, permitiendo representar gráficamente algunos aspectos del análisis.

---

## Metodología

El proceso seguido en el proyecto se divide en varias etapas:

### 1. Preparación del dataset
Se cargó el dataset **PROMISE Relabeled NICE**, el cual contiene requisitos etiquetados para determinar si pertenecen a requisitos funcionales o no funcionales. Se revisó la estructura de los datos y se prepararon las variables necesarias para el entrenamiento.

### 2. División de los datos
El conjunto de datos fue dividido utilizando una proporción:

- **70% entrenamiento**
- **30% prueba**

Esto permite entrenar los modelos con una parte de los datos y evaluar su capacidad de generalización con datos no vistos.

### 3. Construcción de modelos de clasificación

#### Árbol de decisión
Se entrenó un modelo de **árbol de decisión** utilizando todas las características del dataset. Este modelo permite interpretar las reglas que determinan la clasificación de los requisitos.

#### Naive Bayes
Se implementó un modelo **Naive Bayes categórico** en dos configuraciones:

1. Utilizando **todas las características del dataset**.
2. Utilizando **solo las 5 características más relevantes**, seleccionadas mediante **información mutua (Mutual Information)**.

### 4. Selección de características
Para mejorar la eficiencia del modelo y reducir dimensionalidad, se aplicó el método de **información mutua**, el cual mide la dependencia estadística entre cada característica y la variable objetivo.

Esto permitió identificar las **cinco características más relevantes** para la clasificación.

### 5. Evaluación de modelos
El desempeño de los modelos fue evaluado mediante:

- **Accuracy**
- **Matriz de confusión**
- **Reporte de clasificación (precision, recall y f1-score)**

Estas métricas permiten analizar qué tan bien los modelos clasifican los requisitos funcionales y no funcionales.

---

## Resultados obtenidos

Los experimentos permitieron:

- Construir un **modelo de árbol de decisión interpretable** para la clasificación de requisitos.
- Comparar el rendimiento de **Naive Bayes utilizando todas las características contra un subconjunto optimizado**.
- Identificar las **características más informativas del dataset** mediante técnicas de selección de atributos.
- Evaluar el impacto de la reducción de características en el desempeño del modelo.

Los resultados obtenidos permiten comprender mejor **qué atributos del dataset contribuyen más a la identificación de requisitos funcionales y no funcionales**, así como analizar el comportamiento de diferentes algoritmos de clasificación.

---

## Conclusión

El uso de técnicas de **aprendizaje automático supervisado**, junto con métodos de **selección de características**, permite construir modelos eficientes para la clasificación automática de requisitos. Este tipo de enfoques contribuye a mejorar procesos de **ingeniería de requisitos**, facilitando la organización y análisis de grandes volúmenes de especificaciones.

---
