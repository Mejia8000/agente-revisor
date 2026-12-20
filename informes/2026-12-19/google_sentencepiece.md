# google/sentencepiece

_Se revisaron los cambios: 1 commits, 4 archivos._

EN UNA LÍNEA: SentencePiece Lite añade funciones en C++ para cargar modelos fácilmente desde memoria y documenta cómo controlar el consumo de memoria caché en varios hilos.

UTILIDAD: Baja

## Qué es
SentencePiece es una herramienta de Google que divide texto en fragmentos o palabras clave (llamados "tokens") para que los modelos de inteligencia artificial puedan entenderlo. Su versión "lite" (ligera) está diseñada en C++ para ejecutarse rápido y con poco consumo de recursos.

## Qué cambió
* **Carga automática de modelos:** Se añadieron las funciones `CreateProcessorFromModelProto` y `CreateProcessorFromSerializedModel` en C++, que permiten iniciar el procesador leyendo directamente el modelo desde memoria, detectando de forma automática si viene en formato tradicional (`.model` / Protobuf) o en formato FlatBuffers.
* **Comprobación rápida de archivos:** Se incluyó un mecanismo (`HasPlausibleFlatBufferHeader`) que revisa el encabezado de los datos de inmediato para saber si es un archivo FlatBuffers válido antes de apartar memoria.
* **Control de memoria en hilos:** Se agregó en la documentación (`README.md`) una guía y un ejemplo de código llamado `BoundedTokenCache`, que sirve para poner un tope máximo a la cantidad de memorias caché que pueden abrirse cuando la aplicación trabaja con muchos hilos a la vez.

## Cosas útiles
* **Ejemplo de código reutilizable en C++:** En `lite/README.md` se incluye la clase `BoundedTokenCache`, útil para desarrolladores que necesiten limitar la memoria RAM al procesar textos de forma masiva en paralelo.
* **Funciones simplificadas de carga:** Ayudan a integrar modelos SentencePiece en aplicaciones C++ sin tener que convertir manualmente los formatos de archivo paso a paso.

## Avisos
* **Lenguaje y dependencias:** Estos cambios son exclusivamente para desarrollo en C++ y requieren bibliotecas como Abseil y FlatBuffers.
* **Copia en memoria:** El código advierte que cargar modelos FlatBuffers con la nueva función realiza una copia en memoria y no es de "cero copias" (*zero-copy*). Para máxima velocidad directa, recomiendan instanciar el procesador nativo.
* **Costos y límites:** Es código abierto y gratuito, sin costos de licencia.

## ¿Sirve para sus proyectos?
**No.** Si tus proyectos consisten en conectar con APIs de IA, usar modelos propios en Python, crear aplicaciones web o automatizaciones, normalmente interactúas con librerías de alto nivel (como la librería oficial de Python de SentencePiece o librerías de Hugging Face) o dejas que las APIs gestionen los tokens. Este cambio está orientado a ingenieros que compilan o modifican motores internos de inferencia ligera directamente en C++.
