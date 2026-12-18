# google/guava

_Se revisaron los cambios: 9 commits, 129 archivos._

EN UNA LÍNEA: Guava, la librería básica de Java de Google, actualizó su código con mejoras en pruebas, caché y colecciones, y eliminó benchmarks antiguos.

UTILIDAD: media

## Qué es
Guava es un conjunto de librerías básicas para Java creado por Google. Tiene 51,928 estrellas en el repositorio. Incluye herramientas para colecciones, caché y otras utilidades de propósito general.

## Qué cambió
Hechos del material:
- TopKSelector ahora hace crecer su búfer de forma perezosa hasta min(2k, Integer.MAX_VALUE) y ya no limita k a Integer.MAX_VALUE / 2.
- RegularImmutableMap de dos entradas comparte 16 tablas hash preasignadas de 4 bytes.
- LocalCache ahora se protege contra "hash flooding" (ataques por colisiones de hash) en cachés con claves fuertes.
- Al iterar AbstractMapBasedMultimap respaldado por CompactHashMap o CompactLinkedHashMap se evitan asignaciones por entrada.
- Se eliminaron los benchmarks MultipleSetContainsBenchmark, PowerSetBenchmark, SetIterationBenchmark, EnumsBenchmark, LazyStackTraceBenchmark y ObjectsBenchmark; internamente se reemplazaron por benchmarks JMH.
- La clase BenchmarkHelpers y sus enums anidados ahora son públicos.
- Se agregó soporte nativo para JUnit 4 mediante TestSuiteBuilderRunner (métodos fromBuilder, fromBuilders y fromRunners) y métodos allTestsRunner() en clases de pruebas de listas, mapas, colas y conjuntos.
- Se migraron FeatureEnumTest y FeatureUtilTest de JUnit 3 a JUnit 4.
- Se agregó la prueba LocalCacheFloodingTest.
- Se limpiaron implementaciones web de colecciones inmutables (detalles no especificados en el resumen).
- Se eliminaron clases RegularImmutable* y SingletonImmutable* en la emulación GWT.

Suposiciones (sin confirmar):
- Que estos cambios ya están publicados en una versión estable (algunos están marcados como @since NEXT).
- Que la protección contra hash flooding evita problemas de seguridad o lentitud por colisiones intencionales.

## Cosas útiles
- Clase TestSuiteBuilderRunner (gratis, parte de guava-testlib): para ejecutar suites de pruebas con JUnit 4.
- Métodos allTestsRunner() en TestsForListsInJavaUtil, TestsForMapsInJavaUtil, TestsForQueuesInJavaUtil y TestsForSetsInJavaUtil.
- TopKSelector con soporte para valores muy grandes de k.
- Método entryReusingIterator en CompactHashMap y CompactLinkedHashMap (reduce asignaciones de memoria al iterar).
- Clase BenchmarkHelpers ahora pública (útil si escriben sus propios benchmarks en Java).
- Licencia visible en los archivos nuevos: Apache License 2.0.

## Avisos
- Es una librería para Java; no sirve directamente si sus proyectos no usan Java.
- Algunos cambios están marcados como @since NEXT, lo que sugiere que pueden pertenecer a una versión aún no liberada (sin confirmar).
- Se eliminaron clases internas de GWT (RegularImmutableBiMap, RegularImmutableList, etc.); si alguien depende de ellas, su código podría romperse.
- Los benchmarks eliminados ya no están disponibles en el código.
- La protección contra hash flooding aplica solo a cachés con claves fuertes y Equivalence.equals() (según el código mostrado).

## ¿Sirve para sus proyectos?
No, a menos que usen Java. Guava es una librería de utilidades generales para Java (colecciones, caché, etc.), no está enfocada en inteligencia artificial ni en automatización web, y no ofrece conectores a APIs de IA ni modelos propios. Si sus proyectos personales o apps web están escritos en Java, podría ser útil como apoyo general, pero no es esencial para los proyectos que describieron.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
