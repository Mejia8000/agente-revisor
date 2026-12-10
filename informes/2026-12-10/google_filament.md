# google/filament

_Se revisaron los cambios: 2 commits, 17 archivos._

EN UNA LÍNEA: El motor de gráficos 3D Filament actualizó su parte de Vulkan y su validación de materiales para fallar menos y reutilizar mejor recursos.

UTILIDAD: baja

## Qué es
Filament es un motor de renderizado en tiempo real. Dibuja gráficos 3D con iluminación realista. Funciona en Android, iOS, Windows, Linux, macOS, WebGPU y WebGL2. El repositorio tiene 20 860 estrellas en GitHub.

## Qué cambió
Hechos (lo que muestra el material):
- Dos cambios recientes: uno rechaza bloques de datos de materiales (UIB) que son demasiado grandes, de forma ordenada. El otro cambia cómo Vulkan maneja los "render pass" para que sean compatibles entre sí.
- En Vulkan: se reescribió la búsqueda y creación de framebuffers y render passes. Ahora se usa una clave basada en las características del render pass (un "hash compatible") en lugar del identificador directo. Esto permite reutilizar más objetos en la memoria caché.
- Se agregó un archivo nuevo de pruebas para el caché de framebuffers de Vulkan y se ampliaron las pruebas del caché de pipelines.
- En materiales: se valida el bloque de interfaz uniforme antes de usarlo. Si los datos vienen de un archivo externo y están mal, el programa los rechaza en lugar de cerrarse de golpe.
- Se agregó la función tryBuild para crear bloques de datos sin fallar si la información es inválida.

Suposiciones (sin confirmar):
- Que estos cambios hacen que el motor sea más rápido o use menos memoria.
- Que los cambios de Vulkan también mejoran WebGPU y WebGL2.

## Cosas útiles
- Código de prueba para Vulkan que se puede reutilizar como referencia: test_VulkanFboCache.cpp y test_VulkanPipelineCache.cpp.
- Ejemplo de validación segura de bloques de datos: la función BufferInterfaceBlock::tryBuild.
- Algunos archivos incluyen aviso de licencia Apache 2.0.

## Avisos
- Requisitos: se necesita saber C++ y Vulkan para modificar o integrar esta parte del motor.
- Límites: los cambios de Vulkan son solo para ese sistema; no se confirma que sirvan para WebGPU ni WebGL2.
- Riesgos: es un motor gráfico pesado, no una herramienta de inteligencia artificial ni de automatización.
- Costos: el material no menciona costos (sin confirmar si hay costos ocultos).
- Licencia: varios archivos dicen Apache 2.0, pero el material no incluye el archivo de licencia completo del repositorio (sin confirmar).

## ¿Sirve para sus proyectos?
No. Filament es un motor de renderizado 3D en tiempo real. Sus proyectos son de inteligencia artificial gratis, conectores a APIs, modelos propios, apps web y automatizaciones. Este motor no sirve para conectar a APIs de IA, entrenar modelos ni hacer automatizaciones. Aunque puede dibujar gráficos en la web (WebGL2 y WebGPU), no está enfocado en esos casos de uso.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
