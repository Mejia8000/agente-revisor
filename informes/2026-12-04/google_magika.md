# google/magika

_Se revisaron los cambios: 2 commits, 20 archivos._

EN UNA LÍNEA: Magika es una herramienta de Google que usa inteligencia artificial para detectar el tipo de contenido de un archivo, y esta actualización solo hace ajustes internos y correcciones menores.
UTILIDAD: media

## Qué es
- Es un proyecto de Google llamado magika.
- Detecta tipos de contenido de archivos usando inteligencia artificial.
- Se presenta como rápido y preciso.
- Tiene más de 18 000 estrellas en su repositorio.
- Incluye una herramienta de línea de comandos (CLI) y librerías para programar.
- Tiene código en Rust, bindings para Python y una interfaz FFI para otros lenguajes.
- Su licencia es Apache-2.0.

## Qué cambió
- Se actualizó la versión de 2.0.0-rc.0 a 2.0.0-rc.1.
- Se actualizó la librería interna tract a la versión 0.23.11 y se fijaron sus dependencias internas.
- Se eliminaron dependencias que ya no se usan (por ejemplo basic-toml, glob y memo-map).
- Se mejoró el verificador del formato SEG-Y (un tipo de archivo de datos).
- Se actualizó el modelo de IA embebido (archivos model.graph.json y model.weights).
- Ahora soporta la operación "Mean" (promedio) en el cargador de modelos y en la fusión de LayerNorm.
- Se hicieron ajustes en el código fuente para manejar datos mutables en convoluciones directas.

## Cosas útiles
- Código fuente abierto bajo licencia Apache-2.0 (gratis para usar, modificar y distribuir).
- Herramienta de línea de comandos lista para usar.
- Librería en Rust para integrar en otros programas.
- Bindings para Python (existen en el repositorio, sin confirmar si están listos para producción en esta versión).
- Soporte para usar tarjetas de video (GPU) con CUDA o Metal para acelerar el trabajo.
- Modelo de IA ya incluido dentro del proyecto, no se necesita descargar uno por separado.

## Avisos
- Esta es una versión "release candidate" (2.0.0-rc.1), no una versión final estable (sin confirmar si es segura para usar en proyectos importantes).
- Requiere instalar Rust (versión 1.91 o 1.93 según la parte del proyecto).
- Está escrito principalmente en Rust; usarlo desde otros lenguajes puede requerir configuración extra.
- La licencia es Apache-2.0, que permite uso gratuito, pero hay que leerla para conocer obligaciones (sin confirmar detalles legales específicos).
- No se menciona costo de uso, pero al correr localmente no parece requerir pago por API (sin confirmar).
- Los cambios son principalmente internos; no hay evidencia de nuevas funciones principales para el usuario final.

## ¿Sirve para sus proyectos?
Sí.
Por qué: Es gratis y de código abierto, puede correr en su propia computadora sin pagar una API, y sirve para automatizaciones que necesiten identificar tipos de archivo (por ejemplo, clasificar archivos subidos o organizar carpetas). Tiene CLI y bindings de Python, lo que puede ayudar en apps web y scripts (sin confirmar que funcione directamente en todas las apps web). Sin embargo, está en versión de prueba (release candidate) y está enfocado en Rust, así que puede requerir trabajo extra para integrarlo si no se usa ese lenguaje. No se menciona que sirva para crear modelos propios ni para conectarse a APIs de IA externas; solo detecta tipos de archivo con su modelo incluido.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
