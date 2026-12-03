# google/guava

_Se revisaron los cambios: 5 commits, 27 archivos._

EN UNA LÍNEA: Guava es una librería gratuita de Java de Google con herramientas básicas para programar, y esta revisión muestra cambios pequeños de limpieza y compatibilidad.
UTILIDAD: media

## Qué es
- Es el repositorio google/guava, descrito como "librerías básicas de Google para Java".
- Tiene 51.923 estrellas en GitHub.
- El código visible está bajo la Licencia Apache 2.0 (se lee en los archivos borrados).

## Qué cambió
Hechos (lo que muestra el material):
- Se unificaron diferencias menores entre la versión para Java y la versión para Android en 5 paquetes.
- Se deshizo un cambio anterior (commit 2f1ebdd...).
- Se borraron clases relacionadas con GWT que ya no se usan.
- Se corrigieron advertencias de la herramienta Error Prone sobre el método hashCode.
- Se borraron tres clases sin usar: ForwardingImmutableList, ForwardingImmutableMap y ForwardingImmutableSet (en las carpetas android y guava).
- Se agregó la anotación @FunctionalInterface a varias interfaces (por ejemplo TearDown, RemovalListener, Weigher, AsyncCallable, AsyncFunction y varias dentro de ClosingFuture).
- Se actualizó documentación y ejemplos en CacheLoader y ComparisonChain.
- Se hicieron cambios menores en pruebas y pruebas de rendimiento.

Suposiciones (sin confirmar):
- Que las clases borradas no se usaban en ningún otro lugar.
- Que el cambio de Objects.hash a Objects.hashCode corrige un problema real.

## Cosas útiles
- Código bajo licencia Apache 2.0, que permite uso gratuito.
- Ejemplo de cómo crear un cargador de caché (CacheLoader) con una expresión lambda en Java.
- Ejemplo de cómo usar Booleans.trueFirst() y Booleans.falseFirst() para ordenar valores verdadero/falso.
- Varias interfaces ahora se pueden usar con expresiones lambda en Java 8 o superior.

## Avisos
- Es una librería para Java. Si sus proyectos no usan Java, no sirve directamente.
- Requiere agregar Guava como dependencia en un proyecto Java (por ejemplo con Maven o Gradle).
- Algunos cambios son solo en pruebas internas y no afectan al uso diario.
- Se borraron clases; si alguien las usaba, su código podría dejar de funcionar (sin confirmar si alguien las usaba).
- Licencia Apache 2.0: permite uso gratuito y comercial, pero obliga a incluir avisos de licencia (sin confirmar detalles legales completos).

## ¿Sirve para sus proyectos?
No, salvo que usen Java.
Por qué: Sus proyectos (IA gratis, conectores a APIs, apps web y automatizaciones) no indican el lenguaje de programación. Guava solo funciona en Java. Si sus apps web o automatizaciones están escritas en Java, sí sirve como librería de utilidades generales. Si usan otro lenguaje (por ejemplo Python o JavaScript), no sirve directamente.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
