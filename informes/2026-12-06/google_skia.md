# google/skia

_Se revisaron los cambios: 141 commits, 278 archivos._

EN UNA LÍNEA: Skia es una biblioteca de gráficos 2D de Google para dibujar texto, formas e imágenes.
UTILIDAD: media

## Qué es
Hechos:
- Skia es una biblioteca completa de gráficos 2D para dibujar texto, geometrías e imágenes. (descripción del repositorio)
- Tiene 11069 estrellas en el repositorio. (campo Estrellas)
- Se muestran 141 commits desde la última revisión. (lista de cambios)
- Incluye el módulo Canvaskit para usar Skia en la web. (carpeta modules/canvaskit/)

Suposiciones:
- Se usa en navegadores y sistemas operativos como Chrome o Android. (sin confirmar)

## Qué cambió
Hechos:
- Se agregó el tipo de color kBGR_888x_SkColorType. (RELEASE_NOTES.md)
- Se agregaron versiones con SkSpan en lugar de punteros crudos para revisar tamaños de búfer en varias funciones. (RELEASE_NOTES.md y archivos de código)
- Se actualizó Emscripten de la versión 4.0.7 a la 7.0.0. (MODULE.bazel y bin/activate-emsdk)
- Se agregaron archivos Docker para compilar con GCC 14.2 en Ubuntu 24.04. (infra/docker/gcc-ubuntu24/)
- Se agregó una opción de compilación llamada RuntimeICU para usar la librería ICU del sistema. (infra/bots/recipe_modules/build/default.py)
- Se eliminaron las configuraciones de prueba de los dispositivos P30, Pixel4a y Pixel4XL. (infra/bots/gen_tasks_logic/)
- Se agregó soporte para la extensión Vulkan VK_KHR_shader_subgroup_uniform_control_flow. (src/gpu/graphite/ y src/gpu/vk/)

Suposiciones:
- Ninguna.

## Cosas útiles
- Canvaskit: herramienta gratuita para ejecutar Skia en navegadores web mediante WebAssembly. (modules/canvaskit/)
- Ejemplos de código reutilizables en docs/examples/. (docs/examples/)
- Código bajo licencia BSD-style. (encabezados de archivos como infra/bots/deps/icu_utils.patch)
- Backends para dibujar en CPU y GPU (Vulkan, Metal, Direct3D, OpenGL). (descripción y cambios en src/gpu/ganesh/ y src/gpu/graphite/)

## Avisos
- Es una biblioteca nativa en C++, no un servicio de inteligencia artificial. (descripción del repositorio)
- No es un conector listo para usar con APIs de IA ni modelos propios. (sin confirmar, inferido de su propósito)
- Muchos cambios son de infraestructura de compilación (Bazel, GN, recetas de CI) y no afectan al uso directo. (hecho, observado en los archivos modificados)
- Licencia: BSD-style. (hecho, encabezados de archivos)

## ¿Sirve para sus proyectos?
No para proyectos personales con IA gratis ni para automatizaciones, porque Skia es una biblioteca de gráficos 2D, no de inteligencia artificial ni de automatización. Sí para apps web, porque Canvaskit permite usar Skia en la web mediante WebAssembly.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
