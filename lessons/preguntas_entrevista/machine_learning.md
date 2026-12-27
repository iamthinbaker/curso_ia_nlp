# Machine Learning

Preguntas sobre conceptos fundamentales de Machine Learning: definiciones, tipos de aprendizaje, preparación de datos, evaluación y métricas.

---

??? question "¿Qué es la Inteligencia Artificial?"

    Es el área de las ciencias de la computación que se centra en implementar procesos que permitan a las máquinas razonar.

??? question "¿Qué es el Machine Learning?"

    Es el área de la inteligencia artificial que permite a las máquinas "aprender" a razonar a partir de datos.

??? question "¿Qué tipos de Machine Learning conoces?"

    Según cómo aprende el modelo:

    - **Supervisado**: aprende de datos etiquetados. Puede ser de **clasificación** (predecir una categoría) o de **regresión** (predecir un número).
    - **No supervisado**: busca patrones en datos sin etiquetar, por ejemplo agrupándolos (**clustering**).
    - **Por refuerzo**: aprende por prueba y error a partir de recompensas.

??? question "¿Qué es el clustering y cuándo lo usarías?"

    Es una técnica de aprendizaje no supervisado que agrupa los datos que se parecen entre sí, sin necesidad de etiquetas (por ejemplo, **K-Means**). Sirve para segmentar clientes, agrupar documentos por tema o explorar unos datos antes de etiquetarlos.

??? question "¿Cómo sabes si unos datos son buenos para entrenar un modelo?"

    Primero, mirando los datos manualmente y entendiendo su significado. Segundo, haciendo un análisis exploratorio que, por medio de estadística y visualización, permita ver su comportamiento en términos de dato.

??? question "¿Cómo haces un análisis exploratorio?"

    Primero viendo el comportamiento de cada variable (**análisis univariable**) para ver si se comportan correctamente. Segundo viendo el comportamiento entre variables (**análisis multivariable**) para ver la dependencia entre ellas. Ambos con estadísticas y visualizaciones.

??? question "¿Qué haces con los valores vacíos o los datos duplicados?"

    Primero, entender por qué aparecen. Con los **valores vacíos** se pueden eliminar las filas si son pocas, o imputarlos con la media, la mediana o a partir de otras columnas. Los **duplicados** se eliminan si son un error, pero a veces son legítimos (dos viviendas idénticas) y conviene mantenerlos.

??? question "¿Cómo evalúas si un modelo es bueno o no?"

    Con las métricas, calculadas sobre datos que el modelo no ha visto. Para modelos de **regresión** se suelen usar métricas como Root Mean Square Error (RMSE). Para **clasificación**, Accuracy, Precision, Recall y F1-score.

??? question "¿Para qué separas los datos en entrenamiento, validación y test?"

    - **Entrenamiento**: para que el modelo aprenda.
    - **Validación**: para elegir hiperparámetros y comparar modelos.
    - **Test**: para medir al final cómo funcionará con datos nuevos. Solo se usa una vez.

    Si hay pocos datos se usa **validación cruzada**: se dividen en K partes y se entrena K veces, dejando fuera una parte distinta cada vez.

??? question "¿Qué es el overfitting y cómo lo evitas?"

    El modelo aprende de memoria los datos de entrenamiento, incluido el ruido, y falla con datos nuevos. Se detecta porque el error en entrenamiento es mucho menor que en test. Se evita con más datos, un modelo más simple, regularización o parando antes el entrenamiento.

    Lo contrario es el **underfitting**: el modelo es demasiado simple y falla incluso con los datos de entrenamiento.

??? question "¿Qué es una matriz de confusión?"

    Es una tabla que cruza la clase real con la predicha: verdaderos positivos, falsos positivos, falsos negativos y verdaderos negativos. De ella salen la accuracy, la precision y el recall, y permite ver en qué clases se equivoca el modelo.

??? question "¿Cuál es la diferencia entre Precision y Recall?"

    - **Recall**: es más importante cuando lo grave es dejar escapar un positivo (decir a un enfermo de cáncer que está sano).
    - **Precision**: es más importante cuando lo grave es dar una falsa alarma (mandar a spam un correo importante).

??? question "¿Por qué la accuracy puede ser engañosa?"

    Cuando las clases están desbalanceadas. Si el 99% de los correos no son spam, un modelo que nunca detecta spam tiene un 99% de accuracy y no sirve para nada. En esos casos hay que mirar la precision, el recall, el F1-score o la matriz de confusión.

??? question "¿Qué librerías conoces?"

    **Scikit-Learn** para modelos de ML, **Pandas** para manipulación de datos y **Matplotlib** o **Seaborn** para visualización.
