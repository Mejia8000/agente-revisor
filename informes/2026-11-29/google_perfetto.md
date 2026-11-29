# google/perfetto

_Repositorio muy grande: se leyó solo el README._

EN UNA LÍNEA: Perfetto es una herramienta gratuita y de código abierto para grabar, ver y analizar cómo se comporta el software y el sistema, sobre todo en Android y Linux.

UTILIDAD: media

## Qué es
Hechos:
- Es un conjunto de herramientas de código abierto para grabar, visualizar y analizar "traces" (cronogramas de actividad del software y el sistema).
- Es el sistema de trazado predeterminado de Android y Chromium.
- La grabación completa del sistema funciona en Android y Linux.
- El SDK, la interfaz web y el procesador de traces también funcionan en macOS y Windows.
- Puede registrar uso de CPU, memoria, llamadas al sistema, eventos de Android, pilas de llamadas y perfiles de memoria.
- Permite agregar puntos de trazado a tu propio código con SDKs en C++ y Rust.
- Abre traces de otras herramientas como Chrome, Linux perf, Firefox Profiler, macOS Instruments, pprof y systrace.
- La interfaz web se ejecuta en el navegador sin instalar nada y los archivos no se suben a internet.
- Trace Processor convierte los traces en tablas para consultarlos con SQL desde la línea de comandos, Python o C++.
- Tiene una función llamada "Perfetto AI skill" para enseñar a agentes de programación a grabar y analizar traces.
- Licencia: Apache 2.0.
- Tiene 6857 estrellas en GitHub.

Suposiciones:
- Que el repositorio contiene más ejemplos y documentación que los mostrados en el README: sin confirmar.

## Qué hay nuevo
Hechos:
- El material proporcionado no menciona novedades ni cambios recientes.

Suposiciones:
- Ninguna.

## Cosas útiles
Hechos:
- Interfaz web gratuita: ui.perfetto.dev (se puede probar con un trace de ejemplo de Android o arrastrar tu propio archivo).
- Herramienta de línea de comandos `tracebox` para Linux.
- Script `record_android_trace` para grabar en Android con adb.
- Paquete de Python `perfetto` para consultar traces con Trace Processor.
- Ejemplo de código Python reutilizable para leer traces y convertirlos a tabla de datos.
- Ejemplo de comando SQL para analizar traces.
- SDKs para instrumentar código en C++ y Rust.
- Soporte para importar traces de muchos formatos externos.

Suposiciones:
- Que los ejemplos de código funcionan sin cambios en tu computadora: sin confirmar.
- Que la función de IA es gratuita y se puede usar con modelos propios: sin confirmar.

## Avisos
Hechos:
- Licencia: Apache 2.0 (uso gratuito y de código abierto).
- Para grabar el sistema completo en Android se necesita un dispositivo conectado por adb.
- Para usar `tracebox` en Linux se necesita ejecutar con sudo.
- El repositorio es muy grande y no se clonó; solo se leyó el README.
- Los traces pueden ocupar varios gigabytes.

Suposiciones:
- Que no hay costos ocultos por usar la interfaz web o las herramientas: sin confirmar.
- Que es seguro usar en proyectos personales sin revisar la licencia completa: sin confirmar.
- Que sirve para conectar APIs de inteligencia artificial o crear modelos propios: sin confirmar.

## ¿Sirve para sus proyectos?
No para proyectos de inteligencia artificial con APIs gratis ni para crear apps web. Sí para automatizaciones de análisis de rendimiento: se puede usar Python y SQL para revisar traces automáticamente, y hay ejemplos de código que se pueden reutilizar. No está diseñado para construir páginas web ni para conectar modelos de IA.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
