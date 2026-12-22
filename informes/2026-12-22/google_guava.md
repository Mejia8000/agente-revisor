# google/guava

_Se revisaron los cambios: 7 commits, 58 archivos._

EN UNA LÍNEA: Guava es una librería gratuita de Google con herramientas comunes para programar en Java.
UTILIDAD: media
## Qué es
Hechos:
- Es un conjunto de librerías básicas de Google para el lenguaje Java.
- Tiene más de 51.000 estrellas en su repositorio, lo que indica que mucha gente lo usa.
- Su código está bajo la licencia Apache 2.0, que permite usarlo gratis en proyectos personales y comerciales.
- Incluye utilidades para colecciones de datos, cadenas de texto, tareas que se ejecutan al mismo tiempo, caché y estructuras como filtros de Bloom.

Suposiciones:
- Es una librería madura y estable (sin confirmar).

## Qué cambió
Hechos:
- Se borraron archivos de pruebas de rendimiento (benchmarks), como StopwatchBenchmark, ImmutableListCreationBenchmark e ImmutableSetHashFloodingDetectionBenchmark.
- Se quitaron muchas anotaciones @SuppressWarnings("CatchingUnchecked") de varios archivos del código.
- En la clase MinMaxPriorityQueue, se cambió la forma de vaciar la lista y copiar datos para usar Arrays.fill y Arrays.copyOf en lugar de bucles manuales y System.arraycopy.
- En TreeRangeSet y TreeRangeMap, se simplificó una comparación usando Comparators.min en lugar de Ordering.natural().min.
- En algunas clases de mapas inmutables para GWT (ImmutableMap, ImmutableBiMap, ImmutableSortedMap y ForwardingImmutableMap), se dejó de usar Collections.emptyMap y singletonMap para usar new HashMap(0) y un método nuevo llamado singletonHashMap.
- Se corrigieron errores menores en ClosingFuture y se agregaron pruebas para detectar fugas de memoria.
- En StreamsTest se cambió Stream.of() por Stream.empty() en una prueba.
- En FlatMapEntrySetTest se usó Iterators.addAll en lugar de un bucle while para copiar elementos.

Suposiciones:
- Estos cambios hacen que el código sea más limpio o más rápido (sin confirmar).
- Las correcciones en ClosingFuture evitan problemas reales de memoria en aplicaciones normales (sin confirmar).

## Cosas útiles
Hechos:
- Es gratis y de código abierto (licencia Apache 2.0).
- Ofrece clases listas para usar como mapas inmutables, colas con prioridad, filtros de Bloom y utilidades para tareas asíncronas (ListenableFuture, ClosingFuture, MoreExecutors).
- El código está en Java y se puede copiar y reutilizar en proyectos que usen ese lenguaje.

Suposiciones:
- Sirve directamente para conectarse a APIs de inteligencia artificial (sin confirmar).
- Incluye modelos de IA listos para usar (sin confirmar; el material no muestra modelos de IA).

## Avisos
Hechos:
- Es una librería para Java, no para JavaScript, Python u otros lenguajes.
- Requiere saber programar en Java para usarla.
- La licencia es Apache 2.0: se permite usar, modificar y distribuir, pero se debe incluir el aviso de licencia.
- Algunos cambios son solo para la versión de Android o GWT (Google Web Toolkit), no para Java estándar.

Suposiciones:
- Puede haber errores no detectados en los cambios recientes (sin confirmar).
- El soporte a largo plazo está garantizado (sin confirmar).

## ¿Sirve para sus proyectos?
No, a menos que usen Java.
Por qué: Guava es una librería de utilidades para el lenguaje Java. Sus proyectos (IA gratis, conectores a APIs, apps web y automatizaciones) pueden estar en cualquier lenguaje. Si no usan Java, no pueden usar Guava directamente. Incluso si usan Java, Guava no trae modelos de IA ni conectores listos para APIs de inteligencia artificial; solo brinda herramientas generales de programación.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
