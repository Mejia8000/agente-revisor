# google-deepmind/sonnet

_Se leyeron 15,000 de 23,555 líneas de código. (límite de 15,000; súbalo en fuentes.json)_

EN UNA LÍNEA: Biblioteca de DeepMind para diseñar y entrenar componentes de redes neuronales personalizadas sobre TensorFlow 2.

UTILIDAD: Baja

## Qué es
Es una librería desarrollada por investigadores de Google DeepMind para construir redes neuronales en Python usando TensorFlow 2. Su objetivo principal es ofrecer bloques modulares y limpios (llamados `snt.Module`) para definir capas matemáticas (como conexiones lineales o convoluciones), arquitecturas y optimizadores, dejando total libertad al programador sobre cómo estructurar el ciclo de entrenamiento.

## Qué hay nuevo
En los archivos del repositorio no se incluye un registro de cambios formal (*changelog*). En el código se observa la versión `2.0.3.dev`, compatibilidad listada en el instalador hasta Python 3.11 y la presencia de herramientas en `snt.functional` para programar de forma funcional (similar a librerías como JAX o Haiku).

## Cosas útiles
* **Capas y bloques listos:** Contiene implementaciones de capas comunes como `Linear` (densas), `Conv2D` (convolucionales para imágenes), `LSTM` y `GRU` (recurrentes para secuencias), y arquitecturas como `MLP` (perceptrón multicapa) y `ResNet50`.
* **Optimizadores incluidos:** Dispone de algoritmos para ajustar los pesos del modelo como `Adam`, `SGD` y `RMSProp`.
* **Ejemplos funcionales:** En la carpeta de ejemplos y el documento principal incluye enlaces a cuadernos gratuitos de Google Colab (clasificación de dígitos MNIST y entrenamiento distribuido) con código en Python listo para estudiar.

## Avisos
* **Requisitos:** Requiere Python (versión 3.6 en adelante) y tener instalados `tensorflow` (versión 2.0 o superior) y `tensorflow-probability`.
* **Licencia:** Apache 2.0 (código abierto, de uso libre).
* **Costos:** La herramienta es totalmente gratuita; los posibles costos dependerán únicamente del consumo de electricidad o servidores en la nube con tarjeta gráfica (GPU/TPU) si se entrenan modelos grandes.
* **Límites y complejidad:** No incluye herramientas de alto nivel para entrenar con un solo comando (a diferencia de Keras); exige programar manualmente las fórmulas de cálculo de gradientes y actualización de datos.
* **Riesgo de adopción:** La mayor parte del desarrollo actual en el sector suele optar directamente por Keras o PyTorch para TensorFlow y Python *(suposición sobre la industria sin confirmar en este repositorio)*.

## ¿Sirve para sus proyectos?
No. 
Para proyectos que se basan en conectar APIs de inteligencia artificial existentes, hacer automatizaciones de oficina o crear aplicaciones web, esta librería no aporta utilidad:
1. No contiene conectores para interactuar con servicios externos ni modelos en la nube.
2. Está orientada al diseño matemático y entrenamiento interno de redes neuronales desde cero.
3. Para crear modelos propios simples en apps web, herramientas como Keras o librerías de inferencia ya empaquetadas resultan mucho más directas y no requieren programar cálculos manuales de bajo nivel.
