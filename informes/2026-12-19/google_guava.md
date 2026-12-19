# google/guava

_Se revisaron los cambios: 4 commits, 66 archivos._

EN UNA LÍNEA: Guava es una librería de Java de Google que se actualizó para proteger sus cachés contra ataques de saturación de hash y hacer otros ajustes internos.

UTILIDAD: media

## Qué es
- Es el repositorio `google/guava`.
- Contiene librerías básicas (core) de Google para el lenguaje Java.
- Tiene 51 929 estrellas en el repositorio.
- Se distribuye bajo la licencia Apache 2.0, según se lee en los encabezados de los archivos de código.

## Qué cambió
Hechos (según la lista de cambios y el código mostrado):
- Se agregó protección a `LocalCache` contra "hash flooding" para cachés con claves fuertes. Esto evita que muchas claves con el mismo hash hagan lenta la caché.
- Se simplificaron inicializadores de arrays en muchas pruebas (por ejemplo, de `new String[] {"a"}` a `String[] {"a"}`).
- Se mantuvo el `ByteSource` de `FileBackedOutputStream` alcanzable durante las lecturas, para evitar que el recolector de basura lo elimine mientras se lee un archivo.
- Se eliminaron dos archivos de pruebas de rendimiento (benchmarks): `CycleDetectingLockFactoryBenchmark` y `MonitorBenchmark`. El material dice que fueron reemplazados internamente por pruebas JMH.
- Se agregó una nueva clase de pruebas llamada `LocalCacheFloodingTest` con muchos casos que verifican que la caché siga funcionando cuando hay muchas colisiones de hash.
- Se modificó el código fuente de `LocalCache.java` para agregar una tabla alternativa (`floodedTable`) basada en `ConcurrentHashMap` que se usa cuando una cadena de entradas en un cubo es muy larga.
- Se modificó `FileBackedOutputStream.java` para usar `reachabilityFence` en `getFile`, `openStream` y `ChannelInputStream`.

Suposiciones (sin confirmar):
- Que estos cambios ya están en la versión principal del repositorio.
- Que la protección contra hash flooding evita ataques de denegación de servicio (el material no lo dice explícitamente).
- Que JMH es mejor que Caliper para las pruebas de rendimiento eliminadas.

## Cosas útiles
- Código de ejemplo reutilizable: las pruebas en `LocalCacheFloodingTest` muestran cómo crear cachés con `CacheBuilder` y cómo probar colisiones de hash.
- Utilidad `CacheBuilder` para crear cachés en Java con expiración, tamaño máximo y valores débiles o suaves.
- Clase `FileBackedOutputStream` para escribir datos en un archivo temporal o en memoria.
- Librería gratuita bajo licencia Apache 2.0.

## Avisos
- Requisito: es para proyectos en Java. No sirve directamente si no usan Java.
- Licencia: Apache 2.0 (permite uso gratuito y comercial, pero requiere incluir avisos de licencia).
- Límite: la protección contra hash flooding solo aplica a cachés con claves fuertes y comparación por defecto (`Equivalence.equals()`). No aplica si se usan claves débiles o equivalencia personalizada.
- Riesgo: los cambios son internos; si actualizan Guava, sus pruebas podrían romperse si dependen de detalles internos de `LocalCache` (sin confirmar).
- Costo: no hay costo por usar la librería.

## ¿Sirve para sus proyectos?
Sí, si sus proyectos personales, apps web o automatizaciones están escritos en Java y necesitan cachés, utilidades de colecciones, manejo de archivos o funciones hash. No, si no usan Java, porque Guava es una librería exclusiva de ese lenguaje.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
