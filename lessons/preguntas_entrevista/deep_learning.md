# Deep Learning

Preguntas sobre redes neuronales, cómo se entrenan, arquitecturas y el flujo de trabajo con modelos preentrenados.

---

??? question "¿Qué es el Deep Learning?"

    Es el área del Machine Learning que se centra en el uso de **redes neuronales** para resolver problemas más complejos (cognitivos) como Computer Vision o generación de lenguaje.

??? question "¿Cómo aprende una red neuronal?"

    Hace una predicción, mide cuánto se ha equivocado con la **función de pérdida** y ajusta sus pesos para equivocarse menos. El **descenso del gradiente** indica en qué dirección mover cada peso, y **backpropagation** calcula esa dirección para todas las capas, desde la salida hacia la entrada. Este proceso se repite con muchos lotes de datos.

??? question "¿Para qué sirve la función de activación?"

    Para añadir no linealidad. Sin ella, por muchas capas que tenga, la red equivale a un modelo lineal y no puede aprender relaciones complejas. Las más comunes son **ReLU** en las capas ocultas y **sigmoid** o **softmax** en la salida de un clasificador.

??? question "¿Qué son el learning rate, el batch size y las épocas?"

    - **Learning rate**: cuánto se mueven los pesos en cada paso. Si es muy alto el entrenamiento no converge, y si es muy bajo tarda demasiado.
    - **Batch size**: cuántos ejemplos se usan en cada actualización de los pesos.
    - **Épocas**: cuántas veces se recorre el dataset completo. Demasiadas pueden provocar overfitting.

??? question "¿Qué tipos/arquitecturas de redes neuronales conoces?"

    Las más conocidas son las **DNN** (redes densas), las **CNN** (imágenes), las **RNN/LSTM** (secuencias, muy usadas en texto antes de los Transformers) y los **Transformers**, que hoy dominan en lenguaje y cada vez más en imagen y audio.

??? question "¿Qué es un embedding?"

    Es una representación vectorial de texto generada a partir de redes neuronales que "contiene" información semántica de la palabra. Las palabras con significados parecidos tienen vectores cercanos.

??? question "¿Qué es un Transformer?"

    Es una arquitectura de red neuronal basada en el **mecanismo de atención**. Nació para problemas de lenguaje y es la base de modelos como **BERT** (entender texto) y **GPT** (generar texto), pero hoy también se usa con imágenes y audio.

??? question "¿Qué es el mecanismo de atención?"

    Permite que cada palabra se fije en las demás palabras del texto y decida cuáles son importantes para entenderla. Por ejemplo, en "me senté en el banco del parque", "banco" se fija en "senté" y "parque" para saber que es un asiento y no una entidad financiera.

??? question "¿Qué diferencia hay entre un encoder (BERT) y un decoder (GPT)?"

    - Un **decoder** como GPT solo mira las palabras anteriores y se entrena para predecir la siguiente. Por eso sirve para generar texto.
    - Un **encoder** como BERT mira el texto entero en las dos direcciones y se entrena rellenando palabras tapadas. Por eso es mejor para entender textos: clasificar, buscar o extraer información.

??? question "¿Qué es el fine-tuning?"

    Es un proceso de entrenamiento que se hace sobre un modelo ya entrenado. Se usa cuando quieres "afinar" un modelo sobre un conjunto de datos concreto, aprovechando el conocimiento previo del modelo base.

??? question "¿Qué es LoRA y por qué se usa?"

    Es una forma de hacer fine-tuning más barata. En lugar de ajustar todos los pesos del modelo, los congela y entrena unas pocas matrices pequeñas que se suman a ellos. Así hace falta mucha menos memoria y se puede afinar un modelo grande con una sola GPU.

??? question "¿Qué librerías conoces?"

    **Keras**, **TensorFlow** y **PyTorch** para redes neuronales, y **Hugging Face** para trabajar con Transformers y modelos preentrenados. En el curso usamos Keras y Hugging Face.
