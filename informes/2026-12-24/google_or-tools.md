# google/or-tools

_Se revisaron los cambios: 1 commits, 14 archivos._

EN UNA LÍNEA: Google OR-Tools incorporó una mejora interna a su solucionador matemático para detectar automáticamente restricciones de capacidad en problemas de horarios y tareas.

UTILIDAD: Baja

## Qué es
Google OR-Tools es una herramienta de código abierto desarrollada por Google para resolver problemas complejos de optimización matemática, como organizar rutas de transporte, asignar horarios de empleados o planificar turnos y máquinas.

## Qué cambió
* **Detección automática de restricciones:** Se agregaron nuevos componentes internos (`inferred_constraints.cc` y `.h`) para que el motor CP-SAT infiera automáticamente restricciones acumulativas (por ejemplo, límites de capacidad compartida entre varias máquinas) sin que el usuario tenga que configurarlas a mano.
* **Eliminación de configuración manual:** Se quitó la opción manual `--use_cumulative_relaxation` y el código auxiliar correspondiente del ejemplo en C++ (`jobshop_sat`), ya que ahora el sistema hace este trabajo de forma interna e inteligente.
* **Compartición entre procesos:** Las restricciones inferidas ahora se calculan una sola vez y se comparten de forma inmutable entre los diferentes procesos de búsqueda en paralelo (`SharedClasses`).

## Cosas útiles
* **Ejemplos de código C++:** El archivo `ortools/sat/inferred_constraints_test.cc` incluye ejemplos prácticos de cómo definir tareas con intervalos de tiempo (`IntervalVar`), alternativas excluyentes (`AddExactlyOne`) y máquinas que no pueden solaparse (`AddNoOverlap`).
* No incluye modelos de inteligencia artificial, APIs web ni servicios nuevos.

## Avisos
* **Licencia:** Apache 2.0 (gratuito y de código abierto).
* **Compatibilidad:** Quienes compilen o usen directamente los ejemplos de C++ de *jobshop* deben notar que la opción de línea de comandos `use_cumulative_relaxation` ya no existe y provocará error si se utiliza.
* **Requisitos:** Requiere un entorno de compilación de C++ moderno y herramientas como Bazel o CMake si se compila desde el código fuente.

## ¿Sirve para sus proyectos?
No. Sus proyectos están enfocados en aplicaciones web, automatizaciones y conectores para APIs o modelos de inteligencia artificial. Esta actualización corresponde a un ajuste técnico interno de un motor de cálculo matemático y optimización de operaciones, por lo que no aporta valor directo a la creación de apps web o flujos con IA.
