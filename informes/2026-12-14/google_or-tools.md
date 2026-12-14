# google/or-tools

_Se revisaron los cambios: 7 commits, 78 archivos._

EN UNA LÍNEA: Actualización interna de OR-Tools que reestructura la compilación en bibliotecas modulares y moderniza la lectura de archivos de datos.

UTILIDAD: Baja (para proyectos de conectores de IA y desarrollo web estándar; solo tendría utilidad si necesitas resolver problemas matemáticos de optimización y rutas).

## Qué es
Es una suite de herramientas de software de Google (escrita en C++, con adaptadores para Python, Java, .NET y Julia) especializada en "investigación de operaciones". Sirve para resolver problemas de optimización matemática avanzada, como asignación de tareas, horarios de trabajo, empaquetado en contenedores y rutas de vehículos. No es una herramienta de inteligencia artificial generativa ni de modelos de lenguaje (LLMs).

## Qué cambió
* **Cambio en la compilación (CMake):** La biblioteca principal `ortools` pasa a ser una "biblioteca de interfaz" (*interface library*). Ya no se genera un único archivo binario monolítico; ahora se divide y enlaza en submódulos separados como `ortools_core`, `ortools_math_opt`, `ortools_routing`, etc.
* **Nueva utilidad de lectura (`LineReader`):** Se agregó un lector de líneas en C++ más seguro y eficiente (`ortools/util/line_reader.h`), con límites configurables de memoria para evitar fallos por archivos gigantes o comprimidos maliciosos (.gz, .bz2).
* **Modernización de analizadores de archivos (*parsers*):** Varios lectores de formatos de problemas (empaquetado 2D, planificación de tareas JSSP y RCPSP, problemas de flujo) ahora usan funciones estáticas que devuelven resultados y errores directos (`absl::StatusOr`) en lugar de mantener objetos con estado.
* **Ajuste en la API de Python para RCPSP:** Se simplificó la función para leer archivos de planificación; ahora se invoca directamente `rcpsp.parse_file(...)`.
* **Mejoras internas de rendimiento y correcciones:** Optimizaciones en el crecimiento de memoria del resolvedor lineal Glop, corrección de limpieza de bits en operaciones de conjuntos (`Bitset64`) y mejor control de desbordamiento en operaciones aritméticas de intervalos.

## Cosas útiles
* **Ejemplos prácticos en C++ y Python:** En la carpeta `examples/` se incluyen implementaciones para resolver problemas reales (rutas de vehículos, asignación de turnos, problemas de flujo en redes, acertijos de restricciones).
* **Lector de texto seguro en C++ (`LineReader`):** El código nuevo en `ortools/util/line_reader.h` puede reutilizarse si programas en C++ y necesitas leer archivos de texto o comprimidos línea por línea con protección contra exceso de memoria.
* **Software 100% gratuito:** No requiere pagos ni claves de suscripción.

## Avisos
* **Licencia:** Apache 2.0 (código abierto, permite uso comercial y modificaciones).
* **Requisitos técnicos:** Requiere compilador compatible con C++20 si se compila desde el código fuente; si se usa en Python, requiere paquetes binarios precompilados.
* **Incompatibilidad de código (Breaking changes):** 
  * Quienes consumían los binarios dinámicos nativos (`libortools.so` o `ortools.dll`) directamente deben actualizar sus rutas para enlazar a `ortools_core` y submódulos específicos.
  * Cambiaron las llamadas C++ de varios *parsers* (como `BinPacking2dParser`, `JsspParser` y `RcpspParser`).
  * En Python, el módulo `rcpsp` ya no usa la clase `RcpspParser()`.
* **Límites:** Está diseñado para optimización matemática y algorítmica; no procesa lenguaje natural, audio ni imágenes (sin confirmar si en el futuro integrarán conectores directos a modelos fundacionales).

## ¿Sirve para sus proyectos?
**No.** 
Para sus proyectos enfocados en inteligencia artificial gratuita (APIs de LLMs, modelos propios), aplicaciones web y automatizaciones generales, esta biblioteca no aporta funciones relevantes. Solo tendría sentido incorporarla si dentro de una aplicación web o automatización requieres un motor específico para calcular rutas logísticas óptimas, cuadrantes de turnos complejos o empaquetado de pedidos.
