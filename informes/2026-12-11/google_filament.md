# google/filament

_Se revisaron los cambios: 3 commits, 23 archivos._

EN UNA LÍNEA: Filament, el motor de renderizado 3D de Google, quitó una opción antigua de sombras y corrigió problemas de memoria en Android y Apple.
UTILIDAD: baja

## Qué es
Filament es un motor de renderizado en tiempo real basado en física de Google. Sirve para dibujar gráficos 3D en Android, iOS, Windows, Linux, macOS, WebGPU y WebGL2. El repositorio tiene 20 863 estrellas.

## Qué cambió
Hechos (lo que muestra el material):
- Se eliminó el bit SRE, que era una opción para que los objetos recibieran sombras. Ahora eso se maneja como un ajuste en tiempo de ejecución, no como una versión separada del shader.
- Se corrigió la organización de la memoria en BufferPoolAllocator de la clase View, alineándola a 16 bytes. Esto evita errores en Android x86 de 32 bits y en procesadores Apple ARM64.
- En el visor de modelos de Android y en el visor gltf, se simplificó el uso de skipFrame para saltar frames cuando no se debe renderizar.
- Al pausar la app del visor gltf en Android, se liberan cachés temporales y se libera memoria de la GPU.
- Se subió la versión de materiales de 82 a 83.
- Se agregaron pruebas para BufferPoolAllocator.
- Se redujo la cantidad de bits de variante de 6 a 5, pasando de 64 a 32 variantes posibles.
- Se borraron pruebas y referencias al bit SRE en el código.

Suposiciones (sin confirmar):
- Que quitar el bit SRE hace que el motor rinda mejor o use menos memoria.
- Que la corrección de memoria evita fallos gráficos reales en esos dispositivos.
- Que los cambios en skipFrame mejoran la batería o la fluidez en Android.
- Que la versión 83 de materiales no funciona con materiales hechos en la versión 82.

## Cosas útiles
- Código de prueba reutilizable: test_BufferPoolAllocator.cpp, que verifica que la memoria esté bien alineada y que los buffers se reutilicen.
- Ejemplo en Kotlin para Android: cómo liberar memoria al pausar la app usando flushAndWait y skipFrame con RECLAIM_MEMORY.
- Ejemplo de uso de Renderer.SkipFrameHint (por ejemplo, SPURIOUS, DISPLAY_STUFFED, RECLAIM_MEMORY).
- Parte del código usa licencia Apache 2.0 (se ve en los archivos de prueba).

## Avisos
- Requisitos: se necesita saber programar en C++ y entender gráficos 3D; no es para principiantes.
- Licencia: al menos algunos archivos de prueba usan Apache License 2.0 (sin confirmar que todo el repositorio use esa licencia).
- Cambio importante: la versión de materiales cambió de 82 a 83; materiales viejos podrían necesitar recompilarse (sin confirmar).
- Este motor es para gráficos 3D, no para inteligencia artificial ni automatización web.
- Algunos cambios son internos y pueden obligar a actualizar el código si se usa la API directamente.

## ¿Sirve para sus proyectos?
No. Sus proyectos son de inteligencia artificial gratis, conectores a APIs, modelos propios, apps web y automatizaciones. Filament es un motor de renderizado 3D para gráficos en tiempo real, no está hecho para IA, conectores de APIs ni automatizaciones. Solo serviría si sus apps necesitan gráficos 3D avanzados en Android, iOS, escritorio o web.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
