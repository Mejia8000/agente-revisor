# google/googletest

_Se revisaron los cambios: 1 commits, 9 archivos._

EN UNA LÍNEA: GoogleTest agregó una opción para evitar que las pruebas de falla creen archivos de volcadura de memoria.
UTILIDAD: baja

## Qué es
GoogleTest es un framework de pruebas para el lenguaje C++ (hecho). El repositorio tiene 39 886 estrellas (hecho). Este cambio añade una opción llamada `death_test_core_dumps` (hecho).

## Qué cambió
- Se agregó la opción `death_test_core_dumps`, que está activada por defecto (hecho).
- Cuando se desactiva, GoogleTest intenta impedir que los procesos hijo de las pruebas de falla escriban archivos de volcadura o activen manejadores de volcadura (hecho).
- Se usa la función `setrlimit` con `RLIMIT_CORE` y, en Linux como respaldo, `prctl(PR_SET_DUMPABLE, 0)` (hecho).
- Se agregaron pruebas automáticas y texto de ayuda para la nueva opción (hecho).
- Solo aplica en sistemas que no son Windows ni Fuchsia y que tienen `RLIMIT_CORE` (hecho).
- Que esto ahorre espacio en disco o tiempo en contenedores es una interpretación del comentario del código (sin confirmar).

## Cosas útiles
- Código de ejemplo en C++: función `DisableCoreDumpsInDeathTestChild` que ajusta límites de volcadura tras dividir el proceso (`fork`) (hecho).
- Opción de línea de comandos: `--gtest_death_test_core_dumps=0` (hecho).
- GoogleTest es un proyecto público de Google (hecho). El material no menciona si tiene costo (hecho).

## Avisos
- Requiere usar GoogleTest en C++; no es un servicio web ni una API de inteligencia artificial (hecho).
- Solo funciona en sistemas compatibles (Linux y similares; no Windows ni Fuchsia) (hecho).
- El material no menciona licencia ni costos (hecho).
- Desactivar los volcados de memoria puede ocultar información útil para depurar fallas (sin confirmar).
- Puede afectar pruebas que dependen de que se generen archivos de volcadura (sin confirmar).

## ¿Sirve para sus proyectos?
No. Sus proyectos son personales con IA gratis, conectores a APIs, apps web y automatizaciones. Este cambio es para pruebas de C++ que verifican fallas controladas (pruebas de muerte) y no aplica directamente a conectores a APIs, modelos de IA ni automatizaciones web (hecho, según el alcance del cambio y sus proyectos).

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
