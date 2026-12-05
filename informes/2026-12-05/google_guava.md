# google/guava

_Se revisaron los cambios: 3 commits, 12 archivos._

EN UNA LÍNEA: Optimizaciones internas en la librería Java de Google para ahorrar memoria en mapas de datos y reducir el tamaño de código web compilado.

UTILIDAD: Baja

## Qué es
Es Google Guava, una biblioteca muy conocida para el lenguaje de programación Java que ofrece herramientas y estructuras de datos adicionales (como listas y mapas avanzados).

## Qué cambió
*   **Ahorro de memoria en mapas (`CompactHashMap`):** Antes se guardaban las claves y los valores en dos listas separadas. Ahora se combinan de forma intercalada en una sola lista interna (`keysAndValues`), lo que reduce el consumo de memoria.
*   **Mejora para aplicaciones web (`guava-gwt`):** Se simplificó la forma en que se construyen las listas inmutables (`ImmutableList`) para que el resultado final al compilar a JavaScript o WebAssembly (Wasm) sea más pequeño y ligero.
*   **Menos código redundante:** Se quitó una capa de envoltura innecesaria (`unmodifiableList`) dentro de las listas inmutables regulares.

## Cosas útiles
*   No incluye modelos de inteligencia artificial, APIs de servicios externos ni herramientas listas para usar sin programar en Java.
*   Si programas en Java, estas mejoras se aplican automáticamente al actualizar la versión de la librería, sin necesidad de cambiar tu código.

## Avisos
*   **Requisitos:** Solo sirve para proyectos desarrollados con el lenguaje Java (o proyectos que compilan Java a la web).
*   **Límites de tamaño:** Al unir las claves y valores en una sola lista, se añadió un límite máximo de elementos (`MAX_ENTRIES_CAPACITY`) para no sobrepasar el límite de memoria por arreglo que permite Java.
*   **Riesgos:** Si tenías código interno que dependía de campos privados de versiones anteriores (como `map.keys` o `map.values`), fallará porque ahora se llama `map.keysAndValues`.
*   **Costos y licencia:** Es completamente gratuita y de código abierto (Licencia Apache 2.0, *sin confirmar en el texto del commit, pero estándar de este repositorio*).

## ¿Sirve para sus proyectos?
No. Sus proyectos están enfocados en inteligencia artificial (conectores de APIs, modelos), aplicaciones web y automatizaciones. Este repositorio es un componente interno de bajo nivel exclusivamente para desarrolladores de Java, por lo que no le proporcionará conectores de IA, modelos ni herramientas de automatización directa.
