# google/or-tools

_Se revisaron los cambios: 16 commits, 120 archivos._

EN UNA LÍNEA: Actualización interna de OR-Tools con nuevo algoritmo de suma precisa, mejoras de velocidad en Python, soporte para leer archivos CPLEX y limpieza de funciones antiguas.
UTILIDAD: Baja

## Qué es
OR-Tools es una biblioteca de código abierto desarrollada por Google para resolver problemas de optimización matemática y logística (por ejemplo: calcular la ruta de reparto más corta, asignar turnos de trabajo o resolver problemas de empaquetado en contenedores).

## Qué cambió
- **Cálculo numérico más exacto:** Se añadió una nueva herramienta en C++ (`NeumaierSum`) para sumar números con decimales reduciendo drásticamente los errores de redondeo.
- **Mejoras en Python (`model_builder`):** Se reorganizó la estructura interna de expresiones lineales (se reemplazaron clases antiguas como `FlatExpr` y `SumArray` por `WeightedSumArray`), mejorando la velocidad y el uso de memoria en operaciones como `+=` y `-=`, además de compatibilidad con versiones recientes de Python.
- **Nuevo lector de archivos LP:** Se incorporó un intérprete (`ParseCplexLp`) capaz de leer problemas matemáticos escritos en el formato CPLEX LP.
- **Ajustes en solucionadores lineales:** El conector con HiGHS ahora reporta de forma más clara las cotas duales en problemas enteros mixtos (MIP) e ignora comentarios en sus configuraciones. Se añadió un módulo dedicado a simplificar variables y restricciones solitarias (`singleton_presolve`).
- **Eliminación de código obsoleto (incompatibilidades):**
  - Se eliminó el soporte de funciones de respuesta (*callbacks*) para el solucionador SCIP desde `MPSolver`; ahora solo se mantienen para Gurobi y Xpress.
  - Se retiraron múltiples funciones y estructuras antiguas sin uso en el solucionador de restricciones (`constraint_solver`), como la clase `RevGrowingArray` y métodos obsoletos para crear listas de variables con punteros sin procesar.
- **Requisitos de Java:** La documentación para compilar el código fuente de Java ahora exige JDK 21.

## Cosas útiles
- No incluye modelos de lenguaje ni servicios web externos (es una librería de algoritmos locales).
- Para quienes programen modelos matemáticos en Python con `model_builder`, la construcción de ecuaciones extensas ahora es más rápida y consume menos memoria de forma transparente.
- Funciones C++ para analizar texto en formato LP de CPLEX (`ParseCplexLp`).

## Avisos
- **Riesgo de incompatibilidad:** Si utilizabas *callbacks* con el solucionador SCIP a través de `MPSolver`, tu código dejará de funcionar porque el archivo `scip_callback` fue eliminado. También se retiraron varias funciones C++ internas de `ModelCache` y `Solver`.
- **Requisitos:** Si compilas el paquete de Java desde el código fuente, necesitas Java 21 (JDK 21) o superior.
- **Licencia:** Apache 2.0 (gratuita y de código abierto).
- **Costos:** La herramienta y sus solucionadores propios (como CP-SAT o Glop) son 100% gratuitos. Ciertos motores comerciales que puede enlazar de forma opcional (como Gurobi o Xpress) requieren licencias de pago por separado.

## ¿Sirve para sus proyectos?
**No.**
**Por qué:** Tus proyectos están enfocados en inteligencia artificial (conectores a APIs de modelos, modelos propios), páginas/aplicaciones web y automatizaciones cotidianas. OR-Tools no sirve para interactuar con modelos de lenguaje (LLMs) ni para crear páginas web; sirve exclusivamente para resolver problemas matemáticos de cálculo operativo y logística. Salvo que en alguna automatización necesites específicamente optimizar rutas de transporte o resolver acertijos matemáticos complejos (*sin confirmar*), esta librería no te aportará utilidad directa.
