# google/or-tools

_Se revisaron los cambios: 4 commits, 110 archivos._

EN UNA LÍNEA: Actualización interna de Google OR-Tools que reorganiza la compilación en Python/CMake, mejora los algoritmos de optimización de rutas y simplifica el preprocesamiento de modelos matemáticos.

UTILIDAD: Baja

## Qué es
OR-Tools es una biblioteca de programación de Google, gratuita y de código abierto, diseñada para resolver problemas matemáticos complejos de logística y optimización (investigación operativa). Sirve, por ejemplo, para planificar las rutas más cortas de camiones de reparto, organizar turnos de trabajo o empaquetar objetos aprovechando el espacio al máximo.

## Qué cambió
- **Reorganización de la compilación:** Se eliminaron decenas de archivos de configuración secundarios (`CMakeLists.txt`) y se unificó la configuración de Python en un solo archivo generado automáticamente (`generated/python.cmake`).
- **Preprocesamiento nativo de modelos:** Se eliminó el módulo anterior dependiente de Glop (`sat_solver_utils`) y se reemplazó el contenedor interno `MPModelProtoWrapper` por `MipModelProtoWrapper`, realizando simplificaciones matemáticas más directas y exactas antes de resolver el problema.
- **Correcciones en evaluaciones lineales:** Se arregló un fallo lógico en `LinearIncrementalEvaluator` donde se comprobaba incorrectamente si un dominio tenía 2 intervalos en vez de 1.
- **Mejoras en el módulo de rutas (`routing`):**
  - Se añadieron nuevas estrategias de búsqueda rápida (generadores LNS llamados "Shaw" y cadenas entre rutas) para encontrar mejores soluciones a problemas de vehículos.
  - Se previenen errores cuando hay paradas obligatorias que no tienen conexiones de entrada o salida.
- **Mejoras en tareas de tiempo (`cumulative`):** Se perfeccionó la detección de tareas que no pueden ocurrir al mismo tiempo para acelerar el cálculo.
- **Generación de código para Java:** Se añadió soporte para compilar enlaces de Java mediante SWIG en el sistema de construcción Bazel.

## Cosas útiles
- **Código y librería gratuitos:** Todo el software se puede instalar gratis en Python mediante `pip install ortools`.
- **Ejemplos reutilizables:** En el repositorio se encuentran cientos de ejemplos de código (en C++ y Python) dentro de las carpetas `examples/` y carpetas de muestras, ideales si necesitas programar asignación de recursos o rutas de viaje.

## Avisos
- **Requisitos:** Si se usa en Python, basta con tener Python instalado. Si se compila desde el código fuente, exige herramientas avanzadas de C++ (soporte para C++17, CMake o Bazel).
- **Licencia:** Apache 2.0 (código abierto, gratuita y apta para proyectos comerciales o personales).
- **Riesgos:** La gran mayoría de los cambios son internos del motor matemático y de los archivos de compilación; *suposición sin confirmar*: no deberían romper el código existente de los usuarios que usan la librería mediante `pip`.

## ¿Sirve para sus proyectos?
**No.** 
Tus proyectos actuales se centran en inteligencia artificial (conectores a APIs de IA, modelos propios), aplicaciones web y automatizaciones. OR-Tools no es un modelo de lenguaje ni una herramienta para crear flujos con IA. Solo te sería de utilidad si tuvieras que añadir a una aplicación web un módulo muy específico de logística (por ejemplo, calcular automáticamente el calendario óptimo de turnos de empleados o la ruta óptima de una flota de vehículos).
