# google/filament

_Se revisaron los cambios: 4 commits, 45 archivos._

EN UNA LÍNEA: Filament es un motor de renderizado 3D en tiempo real que ahora permite indicar por qué se salta un frame para administrar mejor la memoria y las cachés.
UTILIDAD: baja

## Qué es
Filament es un motor de renderizado gráfico en tiempo real basado en física (PBR). Soporta Android, iOS, Windows, Linux, macOS, WebGPU y WebGL2. Es un proyecto de Google con 20 855 estrellas en su repositorio.

## Qué cambió
- Se agregó un parámetro `hint` a `Renderer::skipFrame()` con cuatro opciones: `IDLE`, `SPURIOUS`, `DISPLAY_STUFFED` y `RECLAIM_MEMORY`. Cada opción le dice al motor cómo manejar cachés temporales y trabajo asíncrono cuando no se dibuja un frame.
- Ese mismo enum se agregó en Java y en JavaScript/TypeScript (para la web).
- Se agregaron banderas internas (`SkipFrameFlags`) para los backends Vulkan, Metal, OpenGL, WebGPU y Noop.
- Se agregaron funciones para borrar cachés de inmediato (`evictAll`) en Vulkan, Metal y WebGPU.
- Se cambió la limpieza de `TextureCache`: ahora tiene políticas `AGE`, `KEEP` y `EVICT_ALL`.
- Se agregaron pruebas nuevas para `skipFrame` en Vulkan, WebGPU, Metal y pruebas generales.
- Se corrigió un error en Vulkan con el estado dinámico de escritura de color.
- Se cambió el algoritmo de hash en mapas de identificadores (`HandleAllocator`) para evitar lentitud.
- Se agregó un test para el enum `Renderer$SkipFrameHint` en TypeScript/JavaScript.

Suposiciones (sin confirmar):
- Que estos cambios mejoran el rendimiento o reducen el uso de memoria en aplicaciones reales.
- Que es sencillo integrar Filament en una aplicación web existente.
- Que la licencia permite uso comercial gratuito (algunos archivos nuevos tienen encabezado Apache 2.0, pero el material no muestra la licencia completa del repositorio).

## Cosas útiles
- Ejemplo de código en C++ para usar `skipFrame(0, Renderer::SkipFrameHint::RECLAIM_MEMORY)` junto con `engine->flushAndWait()` antes y después.
- Ejemplo equivalente en Java.
- Código de prueba reutilizable en `test_SkipFrame.cpp`, `test_MetalSkipFrame.mm` y `test_AsyncUploads.cpp`.
- Bindings ya listos para Java y JavaScript/TypeScript.
- Soporte para WebGPU y WebGL2, útil si se quiere hacer gráficos 3D en el navegador.

## Avisos
- Es un motor de gráficos 3D, no una herramienta de IA ni de automatización.
- Requiere conocimientos de C++, Java o JavaScript y de conceptos gráficos (GPU, shaders, render targets).
- Algunos cambios solo aplican a backends específicos (Vulkan, Metal, WebGPU).
- No se menciona costo en el material, pero usar Vulkan, Metal o WebGPU requiere hardware compatible.
- Licencia: sin confirmar (el material no incluye la licencia completa del repositorio).
- Los cambios son de bajo nivel (backends, cachés internas); la mayoría de los usuarios no los modificará directamente.

## ¿Sirve para sus proyectos?
No. Sus proyectos son de IA gratis, conectores a APIs, apps web y automatizaciones. Filament es un motor de renderizado 3D. Solo sería útil si sus apps web necesitan gráficos 3D avanzados con WebGPU o WebGL2, pero no ayuda con IA, modelos propios ni automatizaciones generales.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
