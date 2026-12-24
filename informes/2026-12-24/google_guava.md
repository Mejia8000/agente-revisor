# google/guava

_Se revisaron los cambios: 6 commits, 89 archivos._

EN UNA LÍNEA: Mejoras internas en la biblioteca Java de Google para acelerar la búsqueda en arreglos y evitar errores numéricos al calcular promedios.

UTILIDAD: Baja

## Qué es
Es una biblioteca muy conocida y gratuita para el lenguaje de programación Java creada por Google. Proporciona herramientas auxiliares para trabajar con colecciones de datos, concurrencia, matemáticas, memoria caché y tipos de datos básicos.

## Qué cambió
- **Búsqueda más rápida en arreglos:** Se implementó un algoritmo de búsqueda eficiente (llamado búsqueda en dos sentidos o *Two-Way*) para encontrar secuencias dentro de listas o arreglos de datos primitivos (`boolean`, `short`, `char`, `int`, `long`, `float` y `double`). Esto garantiza que la búsqueda no se vuelva lenta en casos difíciles y no consuma memoria extra.
- **Corrección de errores numéricos:** En las clases de cálculo estadístico (`Stats` y `StatsAccumulator`), se modificó la forma de calcular y combinar promedios para evitar que los números extremadamente grandes o de signos opuestos se desborden (*overflow*).
- **Mantenimiento de pruebas:** Se modernizaron pruebas internas migrando del sistema viejo JUnit 3 al más moderno JUnit 4, y se corrigieron detalles de estilo de código y cierre de tareas pendientes (`ClosingFuture`).

## Cosas útiles
- **Código reutilizable de algoritmos:** El archivo `TwoWaySearch.java` contiene una implementación limpia del algoritmo de búsqueda de secuencias sin consumo de memoria adicional, la cual puede servir de referencia para implementarse en otros lenguajes.
- **Fórmulas estadísticas seguras:** La lógica en `StatsAccumulator.java` muestra cómo calcular medias sin sufrir desbordamiento aritmético con datos enormes.
- **Acceso:** Todo el código es gratuito y de libre acceso.

## Avisos
- **Requisitos:** Exclusivo para proyectos construidos en Java o plataformas compatibles (como Android).
- **Licencia:** Apache 2.0 (código abierto, permite uso comercial y modificaciones sin cobro).
- **Límites:** En números decimales (`float` y `double`), las búsquedas ignoran o devuelven sin coincidencia si se busca el valor especial `NaN`, y consideran iguales a `+0.0` y `-0.0`.
- **Riesgos:** No presenta riesgos nuevos de seguridad o de uso si ya se utilizaba la biblioteca.

## ¿Sirve para sus proyectos?
No. Tus proyectos están orientados a herramientas con inteligencia artificial gratis (conectores a APIs, modelos propios), aplicaciones web y automatizaciones. Guava es exclusivamente para programar en Java, mientras que las tareas de IA, automatización y conectores de API suelen desarrollarse en otros lenguajes como Python o JavaScript (suposición sin confirmar sobre tu tecnología de desarrollo). Además, estos cambios son de optimización de bajo nivel y no agregan funciones listas para usar en IA ni en desarrollo web general.
