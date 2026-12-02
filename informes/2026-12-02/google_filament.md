# google/filament

_Se revisaron los cambios: 4 commits, 20 archivos._

EN UNA LÍNEA: Filament es un motor de renderizado 3D en tiempo real de Google que ahora gestiona mejor la memoria de pipelines en Vulkan y organiza los shaders de forma más eficiente.

UTILIDAD: baja

## Qué es
Filament es un motor de renderizado en tiempo real basado en física (PBR). Soporta Android, iOS, Windows, Linux, macOS, WebGPU y WebGL2. El repositorio tiene 20 828 estrellas.

## Qué cambió
Hechos del material:
- Caché de pipelines en Vulkan: se agregó evicción por tamaño (límite predeterminado de 16 MB) y por cantidad, además del tiempo de uso. Se agregó soporte para consultar el tamaño de binarios de pipeline con la extensión VK_KHR_pipeline_binary.
- Inicio de Vulkan más seguro: si falla crear la instancia, seleccionar el dispositivo o crear el dispositivo lógico, ya no se cierra el programa abruptamente; devuelve error y limpia recursos.
- ThreadMap: se rediseñó para evitar errores de reasignación de ranuras (problema ABA) cuando un hilo termina y otro ocupa su lugar, sin usar candados (locks).
- Caché de programas locales: se agregó ProgramSlotMap para asignar espacios de shaders de forma más compacta y se eliminó el cálculo anterior de tamaño de caché.
- Se eliminó una opción de configuración (feature flag) de evicción de caché de pipelines en Vulkan.
- Se agregaron pruebas automáticas para fallos de Vulkan y para el nuevo mapeo de programas.

Suposiciones (sin confirmar):
- Que estos cambios reducen el uso de memoria o mejoran el rendimiento.
- Que los cambios también afectan a WebGPU o WebGL2 (el material solo muestra cambios explícitos en Vulkan).

## Cosas útiles
Hechos del material:
- Código fuente en C++ para manejo de caché de pipelines Vulkan, ProgramSlotMap y ThreadMap seguro.
- Soporte para WebGL2 y WebGPU (según la descripción del repositorio).
- Los archivos nuevos incluyen texto de licencia Apache 2.0 (sin confirmar que se aplique a todo el repositorio).

Suposiciones (sin confirmar):
- Que el código se puede usar gratis en proyectos personales.
- Que no hay costos ocultos.

## Avisos
Hechos del material:
- Está escrito principalmente en C++.
- Algunos cambios requieren Vulkan y extensiones específicas (VK_KHR_pipeline_binary, VK_KHR_maintenance5).
- No se muestra el archivo LICENSE completo del repositorio en el material.

Suposiciones (sin confirmar):
- Que se necesita conocimiento avanzado de gráficos 3D para usarlo.

## ¿Sirve para sus proyectos?
No. Filament es un motor de renderizado 3D en tiempo real. Sus proyectos son de IA gratis, conectores a APIs, modelos propios, apps web y automatizaciones. El material no muestra conectores de IA, modelos de IA ni herramientas de automatización web. Aunque soporta WebGL2 y WebGPU para apps web, su propósito es renderizar gráficos 3D complejos, no tareas de IA o automatización.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
