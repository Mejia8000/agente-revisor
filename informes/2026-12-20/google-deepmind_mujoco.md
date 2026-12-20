# google-deepmind/mujoco

_Se revisaron los cambios: 3 commits, 10 archivos._

EN UNA LÍNEA: MuJoCo actualiza su visor web moviendo código del navegador a JavaScript compartido y añade generadores de wrappers para sus funciones de física.

UTILIDAD: media

## Qué es
- MuJoCo es un simulador de física de propósito general para sistemas con muchas articulaciones y contacto. (Hecho)
- El repositorio tiene 19 111 estrellas en GitHub. (Hecho)
- Incluye un visor web llamado Studio que corre en el navegador usando WebAssembly. (Hecho)
- Los archivos nuevos tienen licencia Apache 2.0 y copyright de DeepMind, 2026. (Hecho)
- Es un proyecto de Google DeepMind. (sin confirmar)

## Qué cambió
- Se movió código JavaScript que estaba escrito dentro de archivos C++ a archivos .js separados. (Hecho)
- Se agregaron funciones JavaScript para: obtener la dirección del WebSocket, crear un ID de sesión que se guarda al recargar la página, leer y escribir en el almacenamiento del navegador, leer parámetros de la dirección web, copiar texto al portapapeles, leer nombres de archivo de respuestas HTTP y descargar archivos mostrando un aviso de carga. (Hecho)
- Se agregaron pruebas automáticas en Node.js para esas funciones JavaScript. (Hecho)
- Se modificó el script de compilación para ejecutar la nueva prueba del visor web. (Hecho)
- Se generan funciones "forwarder" en C++ para llamar a funciones de MuJoCo con arreglos como punteros. (Hecho)
- En versiones para la web, el archivo browser_helpers.js se agrega automáticamente al compilar. (Hecho)
- Estos cambios hacen el código más fácil de mantener. (sin confirmar)
- Los forwarders sirven para conectar MuJoCo con otros lenguajes, como Python. (sin confirmar)

## Cosas útiles
- Código JavaScript para copiar al portapapeles con alternativa si el navegador no lo permite.
- Función para descargar archivos desde internet y leer su nombre del encabezado de respuesta.
- Ejemplos de cómo leer y guardar configuración (tema, límite de FPS) en el navegador.
- Pruebas en Node.js que pueden servir de plantilla para probar código JavaScript.
- Código C++ de ejemplo para llamar a JavaScript desde Emscripten.
- Generador de wrappers en C++ que puede estudiarse para exponer funciones propias a otros lenguajes.

## Avisos
- La versión web necesita compilar con Emscripten (WebAssembly).
- El portapapeles del navegador solo funciona en sitios seguros (HTTPS o localhost) y tras una acción del usuario.
- El código ya maneja errores si el almacenamiento o el portapapeles están bloqueados.
- Licencia Apache 2.0: uso gratuito, pero obliga a incluir la licencia y los avisos de copyright al redistribuir.
- No se indican costos en el material revisado.
- No se sabe si hay una versión estable publicada con estos cambios. (sin confirmar)

## ¿Sirve para sus proyectos?
No, salvo que necesiten simulación física. MuJoCo es un simulador de robots y objetos físicos, no una herramienta para conectores de IA, modelos de lenguaje ni apps web comunes. Solo les será útil si sus proyectos de automatización o IA incluyen movimiento físico o robótica.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
