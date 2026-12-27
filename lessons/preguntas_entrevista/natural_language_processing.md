# Procesamiento del Lenguaje Natural

Preguntas sobre preprocesamiento de texto, tokenización, representación numérica del lenguaje, modelos de lenguaje y LLMs.

---

??? question "¿Conoces alguna técnica de preprocesamiento de texto?"

    Normalización de texto según el problema (eliminar *stopwords*, lematizar, *stemming*...) y **tokenización**.

??? question "¿Qué es un tokenizador?"

    Es un algoritmo que descompone un texto en las unidades que lo componen y les asigna un valor numérico a cada una de ellas (token ID).

??? question "¿Qué tipos de tokenizadores conoces?"

    - **Word tokenizer** — divide por palabras
    - **Character tokenizer** — divide por caracteres
    - **N-gram tokenizer** — genera secuencias de N unidades
    - **Subpalabras** — divide las palabras en trozos frecuentes. Es lo que usan los LLMs modernos: **BPE** en GPT y **WordPiece** en BERT

??? question "¿Qué es un vectorizador de texto?"

    Consiste en convertir un texto tokenizado en una **representación numérica** para que pueda ser usado por un modelo de Machine Learning.

??? question "¿Qué es TF-IDF y en qué se diferencia de un embedding?"

    **TF-IDF** representa un texto por las palabras que contiene, dando más peso a las que aparecen mucho en ese texto pero poco en el resto. Es rápido y fácil de interpretar, pero no entiende sinónimos. Un **embedding** es un vector aprendido por una red neuronal que captura el significado: "coche" y "automóvil" quedan cerca aunque sean palabras distintas.

??? question "¿Cómo se mide si dos textos se parecen?"

    Se representa cada texto como un vector (con TF-IDF o con embeddings) y se calcula la **similitud del coseno**, que mide el ángulo entre los dos vectores: vale 1 si apuntan en la misma dirección y 0 si no tienen nada que ver. Es la base de los buscadores semánticos.

??? question "¿Cómo aprende word2vec el significado de una palabra?"

    Entrena una red neuronal para predecir las palabras que rodean a cada palabra, es decir, su contexto. Las palabras que aparecen en contextos parecidos acaban con vectores parecidos: "perro" y "gato" quedan cerca porque se usan en frases similares.

??? question "¿Qué es un modelo de lenguaje y qué es la perplejidad?"

    Un **modelo de lenguaje** asigna probabilidades a secuencias de palabras; dicho de otra forma, predice qué palabra viene después. Puede ser tan simple como contar n-gramas o tan complejo como GPT. La **perplejidad** mide cuánto le "sorprende" un texto: cuanto más baja, mejor lo predice. Una perplejidad de 10 equivale a dudar entre 10 palabras en cada paso.

??? question "¿Qué hacen la temperatura y Top P al generar texto?"

    Controlan cuánta aleatoriedad tienen las respuestas. La **temperatura** cambia cuánta ventaja tienen las palabras más probables: baja da respuestas predecibles y alta, respuestas más variadas (y con más errores). **Top P** solo deja elegir entre las palabras más probables hasta que suman una probabilidad P, y descarta el resto.

??? question "¿Cómo se pasa de un modelo como GPT a un asistente como ChatGPT?"

    En tres fases:

    1. **Preentrenamiento**: aprende a predecir la siguiente palabra con enormes cantidades de texto.
    2. **Instruction tuning**: fine-tuning con ejemplos de instrucciones y respuestas, para que aprenda a seguir órdenes.
    3. **RLHF**: varias personas valoran distintas respuestas y el modelo aprende a preferir las mejor valoradas.

??? question "¿Qué son las alucinaciones y cómo se reducen?"

    Son respuestas que suenan convincentes pero son falsas. Ocurren porque el modelo genera el texto más probable, no el verdadero. Se reducen dándole la información necesaria en el prompt (**RAG**: buscar los documentos relevantes y pedirle que responda solo a partir de ellos), pidiéndole que diga cuándo no sabe algo y revisando las respuestas importantes.

??? question "¿Usarías un LLM o un modelo más pequeño para clasificar tickets de soporte?"

    Depende del volumen y de la tarea. Para clasificar en categorías fijas, un modelo pequeño (un clasificador clásico o un encoder tipo BERT) es más barato, más rápido y solo puede responder una de las categorías. Un LLM tiene sentido si hay pocos ejemplos para entrenar, si las categorías cambian a menudo o si además hay que redactar una respuesta. Lo importante es justificar la decisión con coste, velocidad y calidad.

??? question "¿Cuáles son los problemas más comunes cuando trabajas con lenguaje natural?"

    Generalmente el **out-of-vocabulary**: pueden aparecer palabras nuevas, errores ortográficos, URLs, errores de encoding... Es importante saber gestionarlo. Los tokenizadores de subpalabras lo reducen mucho, porque pueden representar cualquier palabra a partir de trozos.

??? question "¿Qué librerías conoces?"

    **spaCy** y **NLTK** para preprocesamiento, **Gensim** para word2vec y **Hugging Face** para Transformers y LLMs.
