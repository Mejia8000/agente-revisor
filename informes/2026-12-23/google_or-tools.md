# google/or-tools

_Se revisaron los cambios: 2 commits, 67 archivos._

EN UNA LÍNEA: Google actualizó OR-Tools, su biblioteca gratuita de optimización y operaciones de investigación, con mejoras en Java, el solucionador SAT y correcciones de compilación.
UTILIDAD: media

## Qué es
- OR-Tools es una biblioteca de Google para resolver problemas de optimización: programación lineal, restricciones, enrutamiento de vehículos, programación de tareas y SAT.
- Tiene más de 14 000 estrellas en GitHub.
- Soporta lenguajes como C++, Python, Java y .NET.
- Es de código abierto bajo licencia Apache 2.0.

## Qué cambió
Hechos (lo que muestra el material):
- Se agregaron muchos ejemplos y pruebas en Java para enrutamiento (VRP, TSP, etc.) y para problemas varios (Sudoku, N-Reinas, mochila, entre otros).
- Se mejoró la compilación de Java con CMake y Bazel, incluyendo copia de librerías compartidas y pruebas con Maven.
- Se reemplazó el solucionador anterior de "variables shaving" por un nuevo `ObjectiveShavingSolver` que soporta ejecución en fragmentos (chunks) en modo de búsqueda intercalada.
- Se agregó tolerancia por restricción en el propagador de límites exactos (`use_per_constraint_tolerance`).
- Se agregaron pruebas nuevas en C++ (`shaving_solver_test`, `sat_shaving_solver_test`) y en Java (routing).
- Se cambió `SatCnfReader::Load` para devolver un estado (`absl::Status`) en lugar de verdadero/falso.
- Se eliminaron archivos de muestra de Glop y de Python init.
- Se reordenaron dependencias de compilación en CMake y Bazel.

Suposiciones (sin confirmar):
- Los cambios buscan mejorar el rendimiento y la estabilidad del solucionador SAT en búsquedas intercaladas.
- La eliminación de `VariablesShavingSolver` se hizo porque el nuevo `ObjectiveShavingSolver` lo reemplaza.

## Cosas útiles
- Ejemplos de código Java reutilizables para problemas de enrutamiento en `ortools/routing/samples/java/`.
- Ejemplos Java en `examples/contrib/` (Sudoku, N-Reinas, mochila, coloreado de mapas, etc.).
- Biblioteca completa de optimización de Google, gratuita, para C++, Python y Java.
- Código de prueba reutilizable para SAT y propagación de límites.

## Avisos
- Requisitos: para compilar desde código se necesita CMake, Bazel, Java (JDK 21 según los archivos POM), Maven, Python, SWIG y protobuf.
- No es una API de IA generativa: es para optimización matemática y operaciones de investigación.
- Licencia: Apache 2.0 (gratis, pero revisar condiciones si se usa en productos comerciales).
- Algunos cambios son internos de compilación y pueden no afectar si se usan paquetes ya compilados.
- El código Java requiere Maven para compilar y ejecutar pruebas.

## ¿Sirve para sus proyectos?
Sí, pero solo si sus apps web o automatizaciones necesitan optimización (rutas de entrega, horarios, asignación de tareas, problemas de mochila). No sirve para IA generativa, conectores a APIs de IA o modelos de lenguaje, porque OR-Tools no es IA generativa. Además, requiere compilar o integrar bibliotecas nativas, lo cual puede ser complejo en proyectos web sencillos.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
