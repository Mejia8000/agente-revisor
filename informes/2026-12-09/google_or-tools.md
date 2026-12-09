# google/or-tools

_Se revisaron los cambios: 2 commits, 3 archivos._

EN UNA LÍNEA: Google corrigió errores de cálculo con números muy grandes y agregó soporte para índices negativos en su herramienta gratuita de optimización OR-Tools.

UTILIDAD: media

## Qué es
Hechos:
- OR-Tools es un conjunto de herramientas de Google para resolver problemas de optimización, como programar tareas, planificar rutas o administrar recursos.
- El repositorio tiene 14,528 estrellas.
- Se muestran dos cambios recientes en el código.

Suposiciones:
- Ninguna confirmada por el material.

## Qué cambió
Hechos:
1. En `ortools/flatzinc/cp_model_fz_solver.cc`:
   - Dos variables pasaron de tipo `int` a `int64_t`, lo que permite manejar números más grandes.
   - Si la cantidad de variables es cero, la función termina sin hacer nada.
   - Se agregó soporte para cuando los valores de base son negativos: ahora ajusta los índices para que empiecen en cero.
2. En `ortools/sat/cumulative_energy.cc`:
   - Se cambió el cálculo de la energía máxima para evitar que el número exceda el límite de `int64` y cause un error (overflow).
   - Ahora el programa se detiene de forma segura si el valor calculado es igual o mayor al límite máximo permitido.
3. En `ortools/sat/cumulative_energy_test.cc`:
   - Se agregó una prueba nueva que verifica que el solucionador encuentre una solución óptima incluso con valores iniciales negativos, sin errores de desbordamiento.

Suposiciones:
- Que estos cambios corrigen problemas reales que ocurrían antes (sin confirmar).
- Que la prueba nueva pasa correctamente (sin confirmar).

## Cosas útiles
- Código de ejemplo reutilizable: la prueba nueva muestra cómo crear modelos con intervalos y restricciones acumulativas (`cumulative`) en C++.
- Herramienta gratuita y de código abierto: OR-Tools de Google.
- Módulos mencionados: CP-SAT y FlatZinc, para modelado de problemas con restricciones.

## Avisos
Hechos:
- El código mostrado está escrito en C++.
- Los cambios son correcciones internas de bajo nivel, no funciones nuevas para el usuario final.
- Se necesita saber programar en C++ y entender optimización con restricciones para usar este código.

Suposiciones:
- Que la biblioteca es gratuita para usar (sin confirmar; no se muestra la licencia en el material).
- Que se puede integrar directamente en apps web (sin confirmar).

## ¿Sirve para sus proyectos?
No. Estos cambios son correcciones técnicas de bajo nivel en una herramienta de optimización operativa, no están relacionados con IA gratis, conectores a APIs de IA ni desarrollo común de apps web. Solo sería útil si sus automatizaciones necesitan resolver problemas complejos de programación, rutas o logística.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
