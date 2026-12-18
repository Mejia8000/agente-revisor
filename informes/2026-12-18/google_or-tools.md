# google/or-tools

_Se revisaron los cambios: 11 commits, 30 archivos._

EN UNA LÍNEA: Google OR-Tools agrega el algoritmo "sifting" a su optimizador lineal Glop, mejora el enrutamiento con CP-SAT y añade validaciones en Python.

UTILIDAD: Baja (para los proyectos descritos).

## Qué es
Es una biblioteca de código abierto creada por Google para resolver problemas matemáticos complejos: optimización combinatoria, programación lineal (LP), problemas de rutas de vehículos (VRP) y programación por restricciones (CP-SAT). Cuenta con soporte para C++, Python, Java y .NET.

## Qué cambió
- **Nuevo algoritmo "sifting" en Glop:** Se implementó una técnica de generación de columnas para resolver problemas lineales donde hay muchísimas más variables que restricciones (matrices muy anchas). Incluye parámetros nuevos de configuración en Protobuf.
- **Enrutamiento (VRP) con CP-SAT:** Se rediseñó la integración de restricciones de disyunción y penalizaciones en modelos homogéneos, y se corrigió el cálculo de cotas inferiores del objetivo (`inner_objective_lower_bound`).
- **Validaciones en Python:** Las funciones `new_var_series` y `new_int_var_series` ahora comprueban elemento por elemento que el límite inferior no sea mayor que el superior, lanzando un error claro (`ValueError`) si no es válido.
- **Corrección en FlatZinc:** Se cambió el tipo del valor derecho (`rhs`) a entero de 64 bits (`int64_t`) para evitar posibles desbordamientos de datos.
- **Sistema de compilación y limpieza:** Ajustes en CMake para exportar símbolos (`OR_MATH_OPT_EXPORT`), soporte actualizado de dependencias como HiGHS (1.16.1) y nuevas funciones matemáticas de bajo nivel (`TwoAdicValuation`).

## Cosas útiles
- **Herramienta gratuita y abierta:** Todo el código y los algoritmos son gratuitos.
- **Validación en Python:** Si usas la biblioteca en Python, la validación temprana de límites en series (`lower_bound <= upper_bound`) ayuda a detectar fallos antes de ejecutar el optimizador.

## Avisos
- **Licencia:** Apache 2.0 (permite uso comercial y privado sin costo).
- **No es IA generativa:** No incluye modelos de lenguaje (LLMs), visión artificial ni conectores a APIs externas de IA. Es software puramente matemático y algorítmico.
- **Requisitos técnicos:** Para compilar desde fuentes requiere C++ moderno, CMake o Bazel, y dependencias externas de optimización matemática.
- **Límites:** El nuevo método *sifting* se activa automáticamente sólo bajo ciertas dimensiones mínimas (por defecto: al menos 50 filas, 5000 columnas y una proporción de 18 columnas por fila).

## ¿Sirve para sus proyectos?
**No.** 
Sus proyectos están orientados a inteligencia artificial gratuita (APIs de LLMs, modelos propios), aplicaciones web y automatizaciones. OR-Tools no ofrece herramientas para conectar APIs de IA ni ejecutar modelos de aprendizaje automático. Solo le serviría si dentro de su aplicación web o automatización necesitara resolver un problema muy específico de logística (rutas óptimas de camiones, horarios de personal o empaquetado de objetos).
