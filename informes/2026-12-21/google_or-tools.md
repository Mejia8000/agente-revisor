# google/or-tools

_Se revisaron los cambios: 15 commits, 245 archivos._

EN UNA LÍNEA: Google publicó actualizaciones de OR-Tools, su biblioteca gratuita de optimización operativa, con correcciones en Python, C++ y Java y cambios en la compilación con Bazel y CMake.

UTILIDAD: baja

## Qué es
Hechos:
- OR-Tools es una biblioteca de Google para investigación de operaciones (optimización).
- Incluye solvers para programación lineal, restricciones, enrutamiento y programación.
- Tiene versiones para C++, Python y Java.
- Los archivos muestran la licencia Apache 2.0.
- El repositorio tiene 14,705 estrellas.

## Qué cambió
Hechos:
- Se corrigió el manejo de etiquetas duplicadas de índice pandas en model_builder de Python.
- Se corrigió el filtrado de índices y el desplazamiento de base 1 en elementos de conjuntos en flatzinc.
- Se registran tipos pybind11 antes de vincular métodos en cp_model_helper de Python.
- Se reworkearon partes de programación (scheduling), SAT, math_opt y la compilación Bazel/CMake.
- Se agregó soporte para nombres de invocación de programas y detección de binarios de prueba en macOS, BSD y Windows.
- Se agregó un hook de postprocesador de solución presuelta y se pulió el objetivo lin_max.
- Se corrigió una prueba aleatoria en glop.
- Se relajó el límite de CheckLimits en una prueba de enrutamiento a 1500 ms.
- Se corrigió LNS en bop.
- Se reworkearon recursos en constraint_solver.
- Se agregaron reglas de código generado para Bazel y archivos CMake generados.
- Se eliminaron varios archivos CMakeLists.txt de componentes individuales.
- Se agregaron pruebas en C++ para bop_lns y constraint_solver/resource.

Suposiciones: sin confirmar.

## Cosas útiles
Hechos:
- Biblioteca gratuita bajo licencia Apache 2.0.
- Enlaces para Python (pybind11) y Java.
- Ejemplos de código en C++, Python y Java para enrutamiento, programación lineal y restricciones.
- Solver CP-SAT para problemas de restricciones.
- Herramientas para enrutamiento de vehículos (VRP).

Suposiciones: sin confirmar.

## Avisos
Hechos:
- Requiere compilación con Bazel o CMake (muchos archivos C++).
- Licencia Apache 2.0.
- Algunas funciones dependen de solvers externos como SCIP, Gurobi, CPLEX, HiGHS, GLPK o PDLP.
- La prueba course_scheduling_test se desactiva si SCIP no está disponible.
- Es una biblioteca grande y compleja, no una API de IA lista para usar.

Suposiciones: sin confirmar.

## ¿Sirve para sus proyectos?
No. OR-Tools es una biblioteca de optimización operativa (enrutamiento, programación, restricciones), no una herramienta para conectar APIs de IA, entrenar modelos propios o crear apps web con IA gratis. Sus proyectos mencionan IA gratis, conectores a APIs y automatizaciones web, para lo cual OR-Tools no está diseñado. Solo sería útil si necesitan resolver problemas de optimización logística o de programación en esos proyectos.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
