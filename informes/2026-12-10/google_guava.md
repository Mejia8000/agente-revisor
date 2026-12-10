# google/guava

_Se revisaron los cambios: 4 commits, 25 archivos._

EN UNA LÍNEA: Guava es una librería gratuita de Google para el lenguaje Java que se actualizó con mejoras internas y más documentación sobre grafos.

UTILIDAD: media

## Qué es
Guava es un conjunto de librerías principales de Google para programar en Java. Tiene más de 51 mil estrellas en su repositorio público. Incluye herramientas para manejar colecciones de datos, grafos (estructuras de nodos y conexiones), caché y textos. Es de código abierto y sus archivos muestran la licencia Apache 2.0, que permite uso gratuito.

## Qué cambió
Hechos (lo que muestra el material):
- Se quitó el uso de un "HashSet" (conjunto para evitar repetir elementos) en el iterador "DistinctKeyIterator".
- Se evitaron búsquedas innecesarias hacia atrás en los iteradores "NodeIterator" y "ValueForKeyIterator".
- Al leer objetos guardados ("readObject"), ahora se usa el método "Platform.newHashMapWithExpectedSize" para reservar espacio desde el inicio.
- Se borraron dos archivos de pruebas de velocidad: "UnsignedLongsBenchmark" y "UnsignedBytesBenchmark" (este último para Android). Fueron reemplazados internamente por pruebas con "JMH", una herramienta para medir rendimiento.
- Se agregó más documentación sobre cómo crear tipos de grafos ("graph"), con ejemplos para grafos que se pueden cambiar y grafos que no se pueden cambiar (inmutables).
- Se simplificaron dos funciones ("flatteningToImmutableListMultimap" y "flatteningToImmutableSetMultimap") para que guarden directamente en constructores ("Builder") de mapas múltiples inmutables. Se eliminó un mapa intermedio y una etapa extra de revisión con ".peek()". Siguen revisando que claves y valores no sean nulos, omiten claves vacías y respetan el orden de los elementos.

Suposiciones (sin confirmar):
- Que estos cambios hacen que la librería use menos memoria o corra más rápido.
- Que "JMH" es una herramienta mejor que la anterior para medir velocidad.

## Cosas útiles
- Librería gratuita y de código abierto (licencia Apache 2.0).
- Código fuente en Java listo para reutilizar en proyectos Java.
- Ejemplos de código para crear grafos con "GraphBuilder", "ImmutableGraph.copyOf" y "Graphs.copyOf".
- Clases "ImmutableListMultimap.Builder" y "ImmutableSetMultimap.Builder" para crear colecciones inmutables de forma sencilla.

## Avisos
- Requisito: es necesario saber programar en Java. No sirve directamente en otros lenguajes como Python o JavaScript.
- Licencia: Apache 2.0 (gratis, pero obliga a incluir avisos de copyright y licencia al usar el código).
- No es una herramienta de inteligencia artificial ni un conector de API listo para usar; es una librería de propósito general para Java.
- Puede aumentar el tamaño del proyecto si solo se necesita una función pequeña (sin confirmar).

## ¿Sirve para sus proyectos?
Sí, solo si sus proyectos están escritos en Java. Guava ofrece herramientas útiles para colecciones, grafos y automatizaciones en Java, lo que puede ayudar en apps web y procesamiento de datos. No sirve si sus proyectos usan otro lenguaje diferente a Java.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
