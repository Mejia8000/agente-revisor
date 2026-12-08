# google/or-tools

_Se revisaron los cambios: 33 commits, 238 archivos._

EN UNA LÍNEA: Google OR-Tools es una biblioteca gratuita de optimización y investigación de operaciones con enlaces para Python y otros lenguajes.

UTILIDAD: media

## Qué es
Hechos (lo que muestra el material):
- Es un repositorio de Google llamado "Operations Research tools".
- Tiene 14 521 estrellas en GitHub.
- Incluye solucionadores para programación lineal, enteros, restricciones (CP-SAT), rutas, flujo de redes y empaquetado.
- Tiene enlaces oficiales para Python, C++, Java y .NET.
- Los archivos de código muestran licencia Apache 2.0.
- Está escrito principalmente en C++, con enlaces generados para otros lenguajes.

Suposiciones:
- Es apto para proyectos personales sin costo (sin confirmar si todos los solucionadores funcionan gratis sin configuración extra).

## Qué cambió
Hechos (lo que muestra el material):
- Se agregó la opción USE_GUROBI en CMake para compilar con Gurobi.
- Se documentó cómo obtener resultados deterministas en CP-SAT.
- Se agregaron pruebas de interfaz Python para envoltorios de grafos.
- Se reorganizaron listas de archivos .proto para C++, Python, Java y .NET.
- Se agregaron pruebas Python para linear_sum_assignment, max_flow y min_cost_flow.
- Se corrigieron errores en CP-SAT (cumulativo, programación, límites de variables continuas, módulo entero).
- Se mejoró el preprocesador GLOP para problemas de enteros mixtos (MIP).
- Se agregaron métodos nuevos a la API Python de enrutamiento (dimensiones, rutas, grupos de recursos, validaciones de índice).
- Se modernizó código C++ usando conceptos de C++20 en varios archivos.
- Se reemplazó std::countl_zero por absl::bit_width en algoritmos de ordenamiento.
- Se agregó manejo de errores al leer archivos en la biblioteca base.
- Se agregaron pruebas de referencia (benchmarks) para PathOperator en búsqueda local.
- Se refactorizó la biblioteca de solucionadores lineales para usar objetivos habilitados dinámicamente (enabled_solvers).

## Cosas útiles
Hechos (lo que muestra el material):
- Biblioteca gratuita y de código abierto (licencia Apache 2.0 visible en archivos).
- Paquete Python disponible (ortools).
- Ejemplos de código en la carpeta examples/.
- Solucionador CP-SAT para restricciones y programación entera.
- Solucionador de rutas para problemas de vehículos (VRP) y viajante (TSP).
- Solucionadores de flujo de redes y programación lineal.
- Ejemplos reutilizables en Python para asignación lineal y flujo máximo/mínimo costo.

## Avisos
Hechos (lo que muestra el material):
- Algunos solucionadores comerciales (Gurobi, CPLEX, Xpress) requieren flags de compilación específicos (por ejemplo, USE_GUROBI).
- La biblioteca está escrita principalmente en C++.
- Los cambios recientes pueden afectar la compilación de proyectos existentes.

Suposiciones:
- Algunos solucionadores de terceros pueden tener costos o licencias separados (sin confirmar).
- La curva de aprendizaje es alta para problemas complejos de optimización (sin confirmar).
- Se requiere instalar el paquete ortools para usar desde Python (sin confirmar si está disponible en PyPI, aunque es lo estándar).

## ¿Sirve para sus proyectos?
Sí, parcialmente. Es útil para automatizaciones que necesiten optimización matemática (rutas, horarios, asignación de tareas, recursos) y tiene enlaces para Python. No está diseñado para conectarse a APIs de IA generativa ni para entrenar modelos de IA propios; es una herramienta de investigación de operaciones y optimización restringida.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
