# google/benchmark

_Se revisaron los cambios: 3 commits, 11 archivos._

EN UNA LÍNEA: Una biblioteca en C++ desarrollada por Google para medir con precisión el tiempo y rendimiento de pequeñas funciones de código.

UTILIDAD: Baja

## Qué es
Es una biblioteca de programación en lenguaje C++ pensada para hacer "microbenchmarking", es decir, pruebas de rendimiento muy detalladas para ver cuántas fracciones de segundo tarda en ejecutarse un pedazo pequeño de código y qué complejidad matemática tiene.

## Qué cambió
- **Soporte para números grandes en Windows:** Se cambió la función interna que lee el número de repeticiones (`strtol` por `strtoll`), permitiendo procesar números de 64 bits sin errores de desbordamiento.
- **Mejor formato en pantalla:** Ahora los resultados de complejidad algorítmica ("Big-O") se imprimen en la consola usando un formato numérico más fácil de leer para las personas (`HumanReadableNumber`).
- **Limpieza de código:** Se resolvieron advertencias del analizador de código `clang-tidy` (por ejemplo, usar `.empty()` para revisar textos vacíos) y se añadieron pruebas para verificar el soporte de números grandes.

## Cosas útiles
- **Código en C++:** Rutinas para medir tiempos y evaluar la complejidad computacional de funciones.
- *Nota:* No incluye modelos de inteligencia artificial, APIs web ni servicios listos para usar en la nube.

## Avisos
- **Requisitos:** Requiere conocimientos de C++ y herramientas de compilación como CMake, GCC, Clang o Visual Studio.
- **Licencia:** Históricamente usa licencia Apache 2.0 (sin confirmar en este extracto de cambios).
- **Costos:** Es una herramienta gratuita y de código abierto.
- **Límites:** Solo mide rendimiento de código en C++; no sirve para medir llamadas de red lentas, páginas web completas ni flujos de trabajo de automatización.

## ¿Sirve para sus proyectos?
**No.** 
Sus proyectos consisten en aplicaciones web, automatizaciones y conectores para inteligencia artificial (habitualmente construidos con lenguajes como Python o JavaScript). Esta biblioteca está diseñada únicamente para optimizar código a muy bajo nivel en C++, por lo que no aporta herramientas para consumir APIs de IA, desplegar modelos ni automatizar tareas.
