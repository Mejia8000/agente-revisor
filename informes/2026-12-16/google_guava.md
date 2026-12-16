# google/guava

_Se revisaron los cambios: 8 commits, 300 archivos._

EN UNA LÍNEA: Guava actualizó sus pruebas internas y reescribió partes de sus mapas y conjuntos ordenados para Java.

UTILIDAD: media

## Qué es
Guava es una biblioteca básica de Google para el lenguaje Java. Incluye utilidades para colecciones, caché, strings, entrada/salida y más. Tiene 51,928 estrellas en GitHub.

## Qué cambió
Hechos (lo que muestra el material):
- Se agregaron anotaciones @Before, @After y @Test a muchas clases de prueba internas para que funcionen con JUnit 3 y JUnit 4.
- Se renombró el método `putDistinctKeysDistinctValues()` a `testPutDistinctKeysDistinctValues()` en `BiMapPutTester` para que JUnit 4 lo reconozca como prueba.
- Se corrigió un error tipográfico en la documentación de `AbstractTester.assertNull`: ahora dice que verifica que el objeto sea `null` (no `non-null`).
- Se eliminó la estrategia `Closer.Suppressor` y la clase `TestSuppressor` (eran privadas del paquete y obsoletas).
- En `RegularImmutableSortedSet`, los métodos `headIndex` y `tailIndex` se reescribieron como `toIndex` y `fromIndex`.
- Se agregó `ImmutableBiMap.builderWithExpectedSize` a la emulación de GWT.
- Se publicaron (la mayoría de) algunas pruebas antiguas de `MapMaker`.
- Se eliminaron los archivos `ApacheBenchmark`, `QuantilesBenchmark` y `StatsBenchmark` (se reemplazaron internamente por JMH) y se hizo público `QuantilesAlgorithm`.
- `ImmutableSortedMap` se aplanó a una representación de 3 campos (`comparator`, `keyOrKeys`, `valueOrValues`) para ser más compacto.
- Se actualizó la documentación de `InternetDomainName` sobre validación de longitud de IDN (es indulgente: no convierte a Punycode antes de verificar longitudes).
- Se agregó el método `testBuilderWithExpectedSize` en pruebas de `ImmutableBiMap`.
- Se agregaron pruebas para `ImmutableSortedMap` (claves de tipo arreglo, comparadores insensibles a mayúsculas, mapas descendentes, submapas).
- Se agregaron pruebas para `ImmutableRangeMap` (mapas descendentes de rangos, submapas de rangos, vistas de mapas ordenados).
- Se modificó `Closer` para usar un método privado `suppress()` en lugar de una interfaz `Suppressor`.

Suposiciones (sin confirmar):
- Que los cambios en las pruebas detectan más errores o mejoran la cobertura.
- Que la nueva representación de 3 campos de `ImmutableSortedMap` reduce el uso de memoria.
- Que eliminar los benchmarks antiguos no afecta a usuarios externos que los usaban.

## Cosas útiles
- Código de prueba reutilizable para colecciones Java (mapas, multimapas, conjuntos, listas, colas) con anotaciones JUnit 4.
- Ejemplo de cómo crear un `ImmutableBiMap` con tamaño esperado: `ImmutableBiMap.builderWithExpectedSize(5).put("uno", 1).buildOrThrow()`.
- Ejemplo de uso de `Closer.create()` para cerrar recursos automáticamente.
- Clase `QuantilesAlgorithm` ahora pública para calcular percentiles y medianas.
- Métodos `toIndex` y `fromIndex` en `RegularImmutableSortedSet` para navegar rangos.
- Método `fromPreSorted` en `ImmutableSortedMap` para crear mapas ordenados sin copiar datos.

## Avisos
- Requiere Java (es una biblioteca para Java, no para otros lenguajes).
- Algunos cambios son solo internos (pruebas y benchmarks) y no afectan el uso diario.
- La eliminación de `Closer.Suppressor` puede romper código que usara esa interfaz privada (aunque era package-private).
- Los benchmarks eliminados ya no están disponibles como ejemplos de rendimiento.
- Licencia: Apache License 2.0 (se ve en los encabezados de los archivos).
- No hay costos mencionados; es de código abierto.
- Riesgo: cambios en clases internas de pruebas podrían afectar proyectos que dependan de `guava-testlib` directamente.

## ¿Sirve para sus proyectos?
No. Sus proyectos son personales con IA gratis (conectores a APIs, modelos propios), apps web y automatizaciones. Guava es una biblioteca de utilidades generales para Java, no está enfocada en inteligencia artificial, no provee conectores a APIs de IA ni modelos propios. Solo sería útil si usan Java y necesitan colecciones avanzadas, pero no para el enfoque de IA gratis que mencionó.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
