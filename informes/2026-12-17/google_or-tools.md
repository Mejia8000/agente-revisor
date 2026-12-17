# google/or-tools

_Se revisaron los cambios: 4 commits, 14 archivos._

EN UNA LÍNEA: Actualización interna de Google OR-Tools que añade validaciones en la biblioteca para C# (.NET), corrige un error en el procesador FlatZinc y reorganiza código interno.

UTILIDAD: Baja

## Qué es
Google OR-Tools es una biblioteca de software creada por Google para resolver problemas matemáticos de optimización, como organizar rutas de vehículos, planificar turnos de trabajo o resolver problemas de lógica y restricciones.

## Qué cambió
- **Mejoras en el soporte para C# (.NET):** Se agregaron múltiples revisiones de seguridad en el código de rutas (comprobaciones para evitar que la aplicación falle si se pasan datos vacíos, índices incorrectos o modelos que aún no están listos).
- **Corrección de error en FlatZinc:** En la función `OrToolsCumulativeOpt`, el sistema verificaba erróneamente el dato número 3 en lugar del dato número 4 (la capacidad). Esto fue corregido.
- **Reorganización de código (bitset):** Se eliminó el archivo `ortools/util/bitset.cc` y sus funciones de manipulación de bits se trasladaron a la sección del motor de restricciones (`constraint_solver/utilities`).
- **Aclaraciones en la documentación de CMake:** Se actualizaron las instrucciones de configuración para compilar el proyecto (por ejemplo, clarificando que el motor de resolución HiGHS viene activado por defecto y corrigiendo opciones de documentación).

## Cosas útiles
- **Código reutilizable en C#:** Los archivos de pruebas (`RoutingDimensionTests.cs` y `RoutingModelTests.cs`) contienen ejemplos claros sobre cómo definir órdenes de prioridad entre paradas y reglas de vehículos en C#.
- No contiene modelos de IA, APIs gratuitas ni herramientas listas para usar en la web.

## Avisos
- **Licencia:** Apache 2.0 (código abierto, permite uso comercial y personal).
- **Requisitos:** Requiere conocimientos de programación en C++, Python, Java o C# (.NET), y herramientas como CMake o Bazel si se compila desde el código fuente.
- **Límites:** No es una herramienta de inteligencia artificial generativa (no procesa texto, imágenes ni interactúa como un chatbot).

## ¿Sirve para sus proyectos?
**No.**
Tus proyectos se centran en aplicaciones web, automatizaciones y conectores con modelos o APIs de IA gratis. Google OR-Tools está diseñado para cálculo numérico y optimización matemática pesada (como logística y transporte). Salvo que en el futuro requieras una automatización específicamente orientada a calcular rutas de reparto óptimas *(sin confirmar)*, estos cambios internos no aportan nada a tus proyectos actuales.
