# google/or-tools

_Se revisaron los cambios: 85 commits, 300 archivos._

EN UNA LÍNEA: Actualización hacia la versión 10.0 (RC2) de la biblioteca de optimización de Google, con múltiples correcciones en el motor CP-SAT, mejoras de velocidad y adopción de C++20.
UTILIDAD: Baja

## Qué es
Google OR-Tools es una caja de herramientas de código abierto para resolver problemas de optimización matemática y de operaciones. Sirve para calcular rutas óptimas de vehículos, asignación de tareas, horarios de personal, empaquetado de contenedores y problemas de programación lineal o lógica (satisfacción de restricciones).

## Qué cambió
* **Preparación de versión:** Se avanzó a la versión de prueba 10.0 Candidata a Lanzamiento 2 (`RC_VERSION=2`).
* **Correcciones en el motor CP-SAT:**
  * Se corrigió un cuelgue al resolver modelos cuando la carga del modelo demuestra que no tiene solución factible (UNSAT) teniendo pistas iniciales (*hints*).
  * Se solucionaron errores de desbordamiento numérico (*overflow* en enteros de 64 bits) y división por cero en restricciones acumulativas (`CumulativeIsAfterSubsetConstraint`).
  * Se corrigió un error de memoria (*use-after-free*) en el módulo de simplificación lógica (`EquivalenceSatSweeping`).
  * Se arregló la búsqueda con comodines (`*`) en los filtros de nombres de sub-resolutores.
  * Se resolvieron fallos al procesar intervalos inactivos o de tamaño menor o igual a cero en restricciones acumulativas y de no superposición (`NoOverlap2D`).
* **Rendimiento en programación lineal (Glop):** Se añadió un gestor incremental de productos escalares (`IncrementalScalarProducts`) en el preprocesador, evitando caídas de velocidad graves (complejidad cuadrática) en problemas con muchas variables simples en una sola fila.
* **Grafos y caminos más cortos:** El algoritmo de caminos mínimos en grafos acíclicos dirigidos (`ShortestPathsOnDag`) ahora admite longitudes en números enteros (`int32_t`, `int64_t`) con aritmética saturada para evitar desbordamientos, además de decimales.
* **Modernización técnica (C++20):** Se migraron funciones internas a estándares de C++20 (nuevos operadores de comparación `<=>`, eliminación de elementos con `std::erase`, y atributos del compilador).
* **Gestión de compilación:** Se reestructuró la forma en que CMake genera los archivos de datos (Protocol Buffers) unificándolos en una biblioteca central (`ortools_proto`), y se actualizaron dependencias de Python para pruebas.

## Cosas útiles
* **Ejemplos de código listos para usar:** En la carpeta `examples/contrib/` y `examples/python/` hay decenas de problemas resueltos en Python (planificación de turnos de enfermería, horarios escolares, problemas de flujo y transporte, corte de materiales).
* **Biblioteca gratuita:** Disponible sin costo mediante `pip install ortools` en Python, así como para C++, Java y .NET (C#).
* **Algoritmo de grafos optimizado:** Herramientas directas para encontrar el camino más corto o los *k* caminos más cortos en grafos de dependencias (`ShortestPathsOnDag`).

## Avisos
* **Licencia:** Código abierto bajo Licencia Apache 2.0 (gratuita para uso personal y comercial).
* **Requisitos:** Si se compila desde el código fuente en C++, ahora exige de forma estricta un compilador compatible con C++20.
* **Estado:** Es una versión preliminar de prueba (Release Candidate 2), por lo que pequeñas fallas residuales aún podrían estar presentes (sin confirmar).
* **No es IA generativa:** No interactúa con modelos de lenguaje (LLM), ni procesa texto, imágenes o sonido.

## ¿Sirve para sus proyectos?
**No.** 
Para sus proyectos enfocados en inteligencia artificial (conexión a APIs de modelos, modelos propios), aplicaciones web y automatizaciones habituales, este paquete no tiene utilidad directa. No sirve para conectar servicios de IA ni para tareas típicas de desarrollo web. Solo le serviría si dentro de alguna automatización o aplicación web necesitara resolver un problema matemático muy específico, como generar turnos de trabajo automáticos o calcular la ruta más corta para repartos.
