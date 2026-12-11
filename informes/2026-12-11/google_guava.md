# google/guava

_Se revisaron los cambios: 7 commits, 43 archivos._

EN UNA LÍNEA: Guava es una librería gratuita de Java con utilidades para colecciones, caché y tareas asíncronas, y esta versión limpia pruebas antiguas y agrega soporte para web.

UTILIDAD: media

## Qué es
Hecho: Es el repositorio google/guava, las librerías principales de Google para el lenguaje Java.
Hecho: Tiene 51 917 estrellas en el repositorio.
Hecho: Su código está bajo la licencia Apache 2.0, que se lee en el encabezado de los archivos.
Hecho: Incluye herramientas para trabajar con colecciones inmutables, mapas, conjuntos, caché y tareas que se ejecutan en segundo plano (futures).

## Qué cambió
Hecho: Se borraron pruebas de rendimiento antiguas (benchmarks) de la herramienta Caliper en varias áreas (texto, caché, entrada/salida) porque internamente las reemplazaron con pruebas JMH.
Hecho: Se hicieron públicas algunas pruebas de `withTimeout` y `scheduleAsync` que antes usaban un ejecutor falso interno de Google.
Hecho: En `ImmutableListMultimap.readObject`, ahora se revisan las claves duplicadas con un `HashSet` y se lanza un error `InvalidObjectException` antes de formar los textos de clave y valor.
Hecho: Las clases `CompactHashMap`, `CompactHashSet`, `CompactLinkedHashMap` y `CompactLinkedHashSet` se marcaron como compatibles con GWT y se agregaron versiones ligeras para GWT/J2CL/J2Wasm que usan `LinkedHashMap` y `LinkedHashSet`.
Hecho: Se hizo pública la clase `BenchmarkHelpers`.
Suposición: Que borrar los benchmarks antiguos no perjudica a quien usa la librería desde fuera (sin confirmar).
Suposición: Que las versiones para GWT/J2CL/J2Wasm se comportan igual que las clases originales en todos los casos (sin confirmar).

## Cosas útiles
Hecho: Código de prueba reutilizable para `CompactHashMap`, `CompactHashSet`, `CompactLinkedHashMap` y `CompactLinkedHashSet`, incluyendo cómo crearlos, manejar claves nulas y verificar el orden de inserción.
Hecho: Ejemplos de pruebas para `withTimeout` en `FuturesTest`, que cubren completar una tarea, que se agote el tiempo, cancelar y escuchar eventos.
Hecho: La librería es gratuita y de código abierto.

## Avisos
Hecho: Es una librería para Java; no sirve directamente en Python, JavaScript u otros lenguajes.
Hecho: Algunas partes están marcadas como incompatibles con J2KT o con GWT en ciertos contextos.
Suposición: Que no hay costos ocultos más allá del tiempo de instalar y aprender la librería (sin confirmar).
Riesgo: Al ser cambios internos y de pruebas, el comportamiento podría ajustarse en versiones futuras sin previo aviso (sin confirmar).

## ¿Sirve para sus proyectos?
Sí. Sirve para apps web y automatizaciones en Java porque ofrece colecciones, caché y utilidades de concurrencia listas para usar. No es una herramienta de inteligencia artificial ni trae conectores de IA integrados, así que para proyectos de IA gratis solo sirve como apoyo general, no como motor de IA.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
