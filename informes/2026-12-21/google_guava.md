# google/guava

_Se revisaron los cambios: 2 commits, 10 archivos._

EN UNA LÍNEA: Guava mejoró la búsqueda de secuencias de bytes y evitó comparaciones innecesarias en mapas de su librería para Java.

UTILIDAD: baja

## Qué es
Hechos:
- google/guava es una colección de librerías básicas para el lenguaje Java, hecha por Google.
- El repositorio tiene 51,932 estrellas.
- Los cambios mostrados tocan las clases `Bytes`, `FlatMapEntrySet` e `ImmutableMap`, además de pruebas y archivos de configuración para Android.

Suposiciones:
- Que estos cambios ya están disponibles para descargar (sin confirmar; el código dice "@since NEXT", lo que puede significar que aún no se publicó).
- Que Google sigue manteniendo el proyecto con regularidad (sin confirmar).

## Qué cambió
Hechos:
1. `Bytes.indexOf` ahora busca una secuencia de bytes dentro de otra usando algoritmos más complejos (Two-Way y Boyer-Moore-Horspool) en lugar de un bucle simple. El documento garantiza que en el peor caso tarda tiempo proporcional al tamaño de los datos y usa muy poca memoria extra.
2. Se agregó documentación que explica esa garantía de velocidad y memoria.
3. En `FlatMapEntrySet` e `ImmutableMap`, antes de comparar dos valores con `.equals()`, el código primero verifica si son el mismo objeto en memoria; si lo son, salta la comparación.
4. Se agregaron muchas pruebas nuevas para verificar que la búsqueda de bytes y las comparaciones de mapas funcionan correctamente.
5. Se agregó una anotación y una clase nueva para ajustar la compatibilidad con Android.

Suposiciones:
- Que el nuevo algoritmo es más rápido en la vida real, no solo en teoría (sin confirmar).
- Que estos cambios no rompen programas existentes que usen versiones anteriores (sin confirmar).

## Cosas útiles
Hechos:
- Código fuente en Java del método `Bytes.indexOf` que se puede leer y reutilizar en proyectos Java.
- Ejemplos de pruebas en `BytesTest.java` que muestran cómo buscar secuencias de bytes.
- Ejemplos de código para contar cuántas veces se llama a `equals()` y `hashCode()` en pruebas.
- El archivo nuevo muestra un encabezado de licencia Apache 2.0.

Suposiciones:
- Que se puede copiar este código en otros proyectos sin problemas legales (sin confirmar; solo se vio el encabezado de un archivo, no la licencia completa del repositorio).

## Avisos
Hechos:
- Es una librería para Java, no una herramienta de inteligencia artificial ni un servicio web.
- Algunas partes están marcadas como incompatibles con entornos como GWT, J2CL, Android emuladores antiguos o Kotlin/JavaScript (anotaciones `@GwtIncompatible`, `@AndroidIncompatible`, `@J2ktIncompatible`, `@J2ObjCIncompatible`).
- Se necesita saber programar en Java para usarlo.

Suposiciones:
- Que hay algún costo por usarlo (sin confirmar; no se menciona costo en el material).
- Que la licencia completa del repositorio es Apache 2.0 (sin confirmar; solo se vio ese encabezado en un archivo nuevo).

## ¿Sirve para sus proyectos?
No.
Por qué: Sus proyectos son de inteligencia artificial gratis, conectores a APIs, modelos propios, apps web y automatizaciones. Guava es una librería de utilidades para Java; no ofrece conectores de IA, modelos entrenados ni herramientas listas para apps web. Solo les serviría si están programando en Java y necesitan buscar secuencias de bytes o comparar mapas de forma eficiente.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
