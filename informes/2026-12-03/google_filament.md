# google/filament

_Se revisaron los cambios: 3 commits, 17 archivos._

EN UNA LÍNEA: Google actualizó Filament, su motor de renderizado 3D, con cambios en el backend Vulkan y nuevas pruebas de concurrencia.
UTILIDAD: baja

## Qué es
Filament es un motor de renderizado en tiempo real basado en reglas físicas (PBR). Funciona en Android, iOS, Windows, Linux, macOS, WebGPU y WebGL2. El repositorio google/filament tiene 20 832 estrellas.

## Qué cambió
Hechos (lo que muestra el material):
- Se agregó seguimiento de uso de buffers en Vulkan para saber cuándo la GPU aún está leyendo un buffer y evitar sobrescribir datos.
- Se cambió la forma de subir datos a buffers de Vulkan: a veces se copia directo a memoria y otras veces se usa un buffer intermedio (staging) con barreras de sincronización.
- Se modificó el caché de conjuntos de descriptores (descriptor sets) de Vulkan para recordar qué está vinculado en cada command buffer y evitar enlaces innecesarios.
- Se agregó detección de cambio de command buffer en el caché de pipelines de Vulkan.
- Se agregó un archivo nuevo de pruebas para el bypass de buffer de staging en Vulkan y se hicieron pruebas más estables para ThreadMap (hilos concurrentes).
- Se hizo un cambio pequeño en PostProcessManager para el orden de uso de materiales en depuración.
- Los tres commits mencionados son: vinculación de material por capa en array blit, corrección de pruebas inestables de ThreadMap, y seguimiento de uso de buffers para bypass de staging en Vulkan.

Suposiciones (sin confirmar):
- Estos cambios mejoran el rendimiento en Vulkan.
- Las pruebas nuevas detectan errores que ocurrían en dispositivos reales.

## Cosas útiles
- Código de ejemplo en C++ para pruebas de renderizado Vulkan (archivo test_VulkanStagingBufferBypass.cpp).
- Ejemplos de cómo crear triángulos, texturas, render targets, programas y descriptor sets en Vulkan dentro del repositorio.
- No se ven modelos de IA, APIs de IA ni herramientas gratis de IA en este material.

## Avisos
- Requisitos: se necesita conocimiento de C++ y Vulkan; es un motor de gráficos 3D, no una librería de IA.
- Licencia: el archivo de prueba nuevo muestra encabezado de Licencia Apache 2.0; la licencia completa del repositorio no está en el material (sin confirmar).
- Costos: no se mencionan costos en el material.
- Límites: está enfocado en renderizado 3D nativo; no es un conector a APIs de IA ni sirve directamente para automatizaciones web.
- Riesgos: cambios en el backend Vulkan pueden afectar estabilidad si se integran sin probar (sin confirmar).

## ¿Sirve para sus proyectos?
No. Sus proyectos son de IA gratis, conectores a APIs, modelos propios, apps web y automatizaciones. Filament es un motor de renderizado 3D para aplicaciones nativas y gráficos avanzados; no tiene relación con IA ni con automatizaciones web según el material.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
