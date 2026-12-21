# google/closure-compiler

_Se revisaron los cambios: 228 commits, 300 archivos._

EN UNA LÍNEA: Closure Compiler es una herramienta de Google que revisa y optimiza código JavaScript.

UTILIDAD: media (sin confirmar)

## Qué es
- Es un verificador y optimizador de JavaScript creado por Google.
- El repositorio tiene 7713 estrellas.
- Está escrito en Java y requiere Java 21.
- Se construye con Maven o Bazel.
- Es una herramienta de compilación (build tool), no una librería para ejecutar en el navegador.

## Qué cambió
- Se agregó documentación de soporte de navegadores: apunta a Chrome, Edge, Firefox y Safari (escritorio y móvil) dentro de la ventana de 30 meses de "Web Platform Baseline". No da garantías para Internet Explorer, Edge antiguo, Node.js, Deno, Bun ni Rhino.
- Se cambió el nombre de `setTranspilePublicClassFields` a `setTranspileClassFields`.
- Se agregó la opción `assumePrivateReadsArePure` (verdadero por defecto) para tratar lecturas de propiedades privadas como sin efectos secundarios.
- Se agregó un workaround para un error de Safari 17/18 con funciones asíncronas suspendidas.
- Se simplificó la codificación de caracteres: solo se admiten US-ASCII y UTF-8.
- Se eliminaron opciones de instrumentación de producción y los flags relacionados (`--instrument_mapping_report`, `--production_instrumentation_array_name`, modos BRANCH y PRODUCTION).
- Se eliminaron las clases `ChromePass`, `ChromeCodingConvention`, `CheckExtraRequiresPassConfig` y `RemoveCastNodes`.
- `RemoveCastNodes` fue reemplazado por `RemoveCastNodesAndTrailingCommas`.
- La publicación de paquetes cambió de Sonatype a "OSS Exit Gate" (Google Artifact Registry).
- Se agregó la regla de conformidad `BanReadableStreamAsyncIteration`.
- Se agregaron externs (definiciones de tipos) para nuevas APIs de navegador: Iterator, Math, Promise, Array, CSS, WebGPU, Portapapeles, entre otros.
- Se mejoró el analizador de mapas de origen (`parseFast`, límite de anidamiento JSON, manejo de prefijos XSSI).
- Se optimizó el uso de memoria en `AbstractScope` para variables declaradas.
- Se agregó filtrado de archivos `--ijs` mediante un manifiesto (`ijsManifest`).

## Cosas útiles
- Externs gratuitos para navegadores y APIs web en las carpetas `externs/browser/` y `contrib/externs/`.
- Pruebas y ejemplos de código en el repositorio que sirven como referencia.
- Herramienta de línea de comandos para compilar y optimizar JavaScript.
- Opción de transpilar JavaScript moderno a versiones más antiguas para mayor compatibilidad.

## Avisos
- Requiere Java 21.
- Requiere Maven o Bazel para construir y usar.
- No es una librería de JavaScript para instalar en un proyecto web; es una herramienta de compilación en Java.
- No soporta ni prueba activamente en Internet Explorer, Edge antiguo, Node.js, Deno, Bun ni Rhino (según el README).
- Algunos cambios rompen compatibilidad con versiones anteriores (renombrado de opciones, eliminación de pases y flags).
- Licencia: Apache 2.0 (visible en los encabezados de los archivos).
- Costo: gratis (código abierto).

## ¿Sirve para sus proyectos?
Sí (sin confirmar). Es útil para apps web porque puede optimizar y reducir el tamaño del JavaScript antes de publicarlo. No es tan útil para conectores a APIs de IA ni para automatizaciones simples, porque es una herramienta de compilación en Java y no una librería de JavaScript lista para usar en esos casos.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
