# google/skia

_Se revisaron los cambios: 57 commits, 118 archivos._

EN UNA LÍNEA: Skia es una biblioteca gráfica 2D de código abierto de Google para dibujar texto, formas e imágenes, con muchas actualizaciones internas y nuevos ejemplos de texto.
UTILIDAD: baja

## Qué es
Hechos:
- Skia es una biblioteca gráfica 2D completa para dibujar texto, geometrías e imágenes. (descripción del repositorio)
- El repositorio tiene 11,114 estrellas. (datos del repositorio)
- El código está principalmente en C++ y usa Bazel y GN para compilar. (archivos BUILD.bazel, BUILD.gn, gn/*.gni)
- Los archivos nuevos incluyen encabezados con licencia BSD-style de Google. (ejemplo: bench/ConvertPixelsBench.cpp, example/external_client/src/paragraph_system_fonts.cpp)

Suposiciones (sin confirmar):
- Que Skia es fácil de instalar para alguien que no programa en C++.

## Qué cambió
Hechos:
- Se agregó un ejemplo nuevo `paragraph_system_fonts` que dibuja texto en varios idiomas (ruso, griego, hebreo, árabe, chino, japonés, coreano) usando fuentes del sistema y lo guarda como PNG. (example/external_client/)
- Se agregaron notas de lanzamiento sobre ICU para Android, filtro de datos de ICU y uso de ICU del sistema en Windows y Linux. (relnotes/)
- Se agregó documentación de usuario para SkParagraph y SkUnicode con ejemplos de código en C++. (site/docs/user/modules/skparagraph.md)
- Se agregó una ruta rápida para convertir un píxel de 1x1 en formato F32 a otros formatos de color. (src/core/SkConvertPixels.cpp, bench/ConvertPixelsBench.cpp)
- Se corrigió el posicionamiento fraccional de glifos sbix en macOS. (gm/scaledemoji.cpp)
- Se actualizaron dependencias externas como Vulkan, Dawn, ANGLE, SPIRV-Tools e ICU. (DEPS, bazel/deps.json)
- Se agregaron pruebas nuevas para límites de varyings en Ganesh, compresión de atlas de glifos y conversión de píxeles. (tests/)
- Se eliminó el dispositivo de prueba AlphaR2 y se agregó el dispositivo Pixel 11 para pruebas en Android. (infra/bots/, jobs.json)
- Se cambiaron las compilaciones de Chromebook de Ubuntu 22.04 a Ubuntu 24.04. (infra/bots/gen_tasks_logic/gen_tasks_logic.go, jobs.json)
- Se actualizó el lenguaje Go de la versión 1.27.4 a la 1.27.5. (go.mod)

Suposiciones (sin confirmar):
- Que la ruta rápida de conversión de píxeles hace más rápido el renderizado en aplicaciones reales.
- Que los cambios en ICU reducen el tamaño del binario en proyectos que usan SkParagraph.

## Cosas útiles
- Ejemplo de código reutilizable: `example/external_client/src/paragraph_system_fonts.cpp` muestra cómo usar SkParagraph con fuentes del sistema en Linux, macOS y Windows.
- Benchmark reutilizable: `bench/ConvertPixelsBench.cpp` para medir conversión de píxeles 1x1.
- Pruebas reutilizables: `tests/GlyphAtlasClampTest.cpp`, `tests/GaneshVaryingLimitTest.cpp`, `tests/ConvertPixelsTest.cpp`.
- Documentación de SkParagraph y SkUnicode con ejemplos de código en C++.
- Todo el código es gratuito y de código abierto (licencia BSD-style).

## Avisos
- Requiere conocimientos de C++ y sistemas de compilación complejos (Bazel, GN, CMake).
- No es una herramienta de IA ni un conector a APIs de IA; es una biblioteca gráfica de bajo nivel.
- Algunas funciones dependen de ICU, lo que puede aumentar el tamaño del binario si se incluyen todos los datos.
- El uso de fuentes del sistema depende de cada sistema operativo y puede requerir configuración adicional.
- No hay costo de licencia porque es de código abierto.
- Muchos cambios son internos de la infraestructura de prueba de Google y pueden no afectar a usuarios externos.

## ¿Sirve para sus proyectos?
No. Skia es una biblioteca gráfica 2D en C++, no un conector a APIs de IA ni un modelo de IA propio. Para apps web requeriría capas adicionales (como compilar a WebAssembly) que no se describen en este material. Para automatizaciones de generación de imágenes podría servir, pero la curva de aprendizaje es alta para alguien que no sabe inglés ni programa en C++.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
