# google/or-tools

_Se revisaron los cambios: 12 commits, 191 archivos._

EN UNA LÍNEA: Google actualizó OR-Tools con cambios en macOS, Java, enrutamiento, redondeo de punto flotante y el solucionador SAT.

UTILIDAD: media

## Qué es
Hechos:
- OR-Tools es un conjunto de herramientas de Google para optimización e investigación de operaciones.
- El repositorio tiene 14,676 estrellas.
- Incluye solucionadores para restricciones, programación lineal, enrutamiento y SAT.

Suposiciones: sin confirmar.

## Qué cambió
Hechos:
- La versión mínima de macOS para compilar subió de 10.15 a 13.3 en varios archivos de construcción.
- Se agregó un archivo C++ nuevo (mode_free_rounding_ops.h) con funciones para redondeo dirigido exacto de suma, resta, multiplicación, división y raíz cuadrada sin cambiar el modo de redondeo del procesador.
- La documentación de Java ahora pide JDK 21 o posterior en lugar de Java 1.8.
- Se agregaron pruebas de C# para enrutamiento (dimensiones, costos de holgura, rangos, intervalos de descanso, validaciones de argumentos).
- Se eliminó la clase BasePathFilter del módulo de enrutamiento.
- Se movieron varios archivos de presolve del solucionador SAT a la carpeta ortools/sat/presolve/.
- Se agregó una estrategia de solucionador llamada "primal_root_lp" para el programa lineal en la raíz del árbol de búsqueda.
- Se agregó una función en la API de C para recibir mensajes de registro del solucionador (SolveCpSetLogCallback).
- Se agregó soporte en Go para callbacks de registro y cancelación de búsqueda con contexto.
- Se agregaron pruebas para detectar desbordamiento (overflow) en expresiones no afines del modelo SAT.

Suposiciones:
- Que los cambios hacen que el software corra más rápido en Mac modernos: sin confirmar.
- Que el nuevo redondeo de punto flotante es más preciso que otros métodos: sin confirmar.

## Cosas útiles
- Código C++ reutilizable y gratuito para redondeo dirigido exacto (funciones como AddRoundUp, MulRoundDown, DivRoundBounds, SqrtRoundBounds).
- Pruebas de C++ para el redondeo de punto flotante que se pueden usar como referencia.
- Ejemplos de código en C# para problemas de enrutamiento con restricciones.
- API en C para obtener logs del solucionador SAT.
- Funciones en Go para detener búsquedas y recibir logs.
- Licencia: Apache 2.0 (código gratuito y de código abierto).

## Avisos
- Requisito: macOS 13.3 o posterior para compilar en Mac (antes era 10.15).
- Requisito: Java JDK 21 o posterior para el wrapper de Java.
- Licencia: Apache License 2.0, se entrega "tal cual" sin garantías.
- El módulo de redondeo requiere tipos IEEE 754 binarios (soporta float, double, long double y binary128).
- Algunos tests del solucionador SAT están desactivados porque tardan mucho tiempo.
- No se mencionan costos porque es software gratuito de código abierto.

## ¿Sirve para sus proyectos?
No. No está diseñado para conectores de IA ni para apps web típicas. Solo sirve si sus automatizaciones necesitan optimización matemática (por ejemplo, rutas, programación o asignación de recursos), lo cual no es el enfoque principal de proyectos de IA gratis o apps web.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
