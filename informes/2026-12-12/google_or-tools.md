# google/or-tools

_Se revisaron los cambios: 13 commits, 34 archivos._

EN UNA LÍNEA: Correcciones internas en el solucionador matemático CP-SAT y una gran ampliación de funciones para el conector de Java en problemas de rutas.

UTILIDAD: baja

## Qué es
Es una librería de Google de código abierto diseñada para resolver problemas matemáticos de optimización combinatoria y logística (por ejemplo: la mejor ruta para una flota de camiones, asignación de turnos o empaquetado de objetos). No es una herramienta de inteligencia artificial generativa ni un modelo de lenguaje.

## Qué cambió
- **Corrección de fallos en el motor CP-SAT:** Se solucionaron errores lógicos en el generador de cortes geométricos 2D (evitando limpiar datos a destiempo), en el cálculo de intervalos no negativos y en las razones de restricciones booleanas (*at-most-one*).
- **Optimización de memoria en rutas:** Se eliminaron copias innecesarias en memoria de funciones de tránsito (*callbacks*) al calcular dimensiones de rutas.
- **Ampliación del conector para Java:** Se agregaron muchas funciones de la versión C++ a Java (estadísticas detalladas de búsqueda, límites personalizados, manejo de restricciones y compatibilidad con listas estándar `List<String>`).
- **Actualización de componentes:** Se subieron versiones de paquetes de cuadernos Jupyter por alertas de seguridad y se actualizó el solucionador externo HiGHS a la versión 1.16.1.

## Cosas útiles
- **Código y herramientas gratis:** Todo el paquete es gratuito y de código abierto.
- **Conector Java:** Si desarrollas en Java y trabajas con problemas de rutas de vehículos, ahora tienes muchas más APIs nativas expuestas sin tener que recurrir directamente a C++.
- **Pruebas reutilizables:** Los archivos de prueba (`RoutingModelTest.java`, `RoutingDimensionTest.java`) contienen ejemplos detallados de cómo configurar modelos de transporte y restricciones de tiempo.

## Avisos
- **Requisitos:** Requiere programar en Python, C++, Java o .NET. Para compilarlo desde el código fuente se necesita CMake o Bazel.
- **Licencia:** Apache 2.0 (gratuita, permite uso personal y comercial).
- **Límites y consumo:** La resolución de modelos grandes corre en tu propia máquina y puede consumir mucha CPU y memoria RAM (suposición sin confirmar para tu hardware).
- **Enfoque técnico:** No sirve para procesar texto, ni para conectar LLMs, ni para crear interfaces de usuario.

## ¿Sirve para sus proyectos?
No. Sus proyectos están enfocados en aplicaciones web, automatizaciones y proyectos personales con IA gratuita (modelos propios y conectores de APIs). OR-Tools es un motor de cálculo matemático para logística e investigación operativa; no tiene relación con modelos de lenguaje, flujos de trabajo de IA generativa ni desarrollo web convencional. Solo tendría utilidad si dentro de una web app necesitara resolver un problema explícito de optimización de rutas o asignación de recursos.
