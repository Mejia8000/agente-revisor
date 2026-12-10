# google/guava

_Se revisaron los cambios: 5 commits, 21 archivos._

EN UNA LÍNEA: Biblioteca de utilidades para Java de Google que actualiza detalles internos de concurrencia, rendimiento de memoria y seguridad al leer datos serializados.

UTILIDAD: Baja

## Qué es
Es Guava, una biblioteca de utilidades fundamentales desarrollada por Google para el lenguaje Java. Proporciona herramientas para colecciones de datos avanzadas, memoria caché local, concurrencia, funciones matemáticas y manejo de cadenas y bytes.

## Qué cambió
En los últimos 5 cambios se aplicaron mejoras y correcciones técnicas internas:
* **Corrección en caché (`LocalCache`):** Al vaciar la caché (`clear()`), ahora se obtiene el bloqueo de control antes de leer la cuenta de elementos, evitando errores cuando otro hilo escribe al mismo tiempo.
* **Seguridad y validación al deserializar (`ImmutableSetMultimap`):** Se añade una verificación con `HashSet` para detectar claves duplicadas al reconstruir el objeto desde bytes y fallar de inmediato con `InvalidObjectException`, evitando transformaciones innecesarias de texto.
* **Ahorro de memoria en colecciones:** Se eliminó la creación innecesaria de objetos intermedios (`ImmutableSortedAsList`) en `ImmutableSortedMap` y `RegularImmutableSortedMultiset`, leyendo directamente la lista de elementos interna.
* **Lectura más rápida de bytes (`load32`):** Se optimizó la lectura de números enteros de 32 bits en memoria usando mecanismos modernos (`VarHandle` en versiones actuales de Java).
* **Pruebas reactivadas:** Se volvieron a habilitar pruebas de partición de listas en el entorno J2KT (conversor de Java a Kotlin).

## Cosas útiles
* **Código reutilizable para pruebas de concurrencia:** El archivo `LocalCacheTest.java` contiene ejemplos de cómo probar carreras entre hilos usando `CountDownLatch`, `Thread.join()` y `AtomicReference` para capturar errores entre procesos paralelos.
* No incluye modelos de inteligencia artificial, ni APIs externas, ni herramientas de integración listas para usar.

## Avisos
* **Requisitos:** Requiere trabajar con el lenguaje de programación Java (JDK).
* **Licencia:** Apache 2.0 (código abierto, gratis y permite uso comercial).
* **Costos:** Ninguno, es completamente gratis.
* **Límites:** Es una biblioteca de bajo nivel para desarrollo en Java; no es un programa listo para usar ni un servicio web.

## ¿Sirve para sus proyectos?
No.
* **Por qué:** No incluye conectores para APIs de inteligencia artificial, no gestiona modelos de IA propios ni ofrece funciones directas para automatizaciones. Solo sería útil si tus aplicaciones web o herramientas de backend estuvieran programadas en Java y necesitaras estructuras de datos o cachés en memoria local (sin confirmar qué lenguaje de programación utilizas en tus proyectos).
