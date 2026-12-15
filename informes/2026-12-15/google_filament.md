# google/filament

_Se revisaron los cambios: 6 commits, 105 archivos._

EN UNA LÍNEA: Filament es un motor de renderizado 3D en tiempo real de Google que ahora usa solo el modo multiview para estéreo y corrige errores en Vulkan y Android.
UTILIDAD: baja

## Qué es
Filament es una librería gratuita de Google para dibujar gráficos 3D realistas en tiempo real. Funciona en Android, iOS, Windows, Linux, macOS, WebGPU y WebGL2. El repositorio tiene 20 883 estrellas.

## Qué cambió
Hechos (lo que muestra el material):
- Se eliminó el modo estereoscópico "instanced". Ahora el único modo estéreo disponible es "multiview".
- El tipo `StereoscopicType::INSTANCED` está marcado como obsoleto y el motor lo trata como si no hubiera estéreo, mostrando una advertencia.
- Metal ya no soporta renderizado estéreo.
- Se actualizaron referencias de la versión 1.81.2 a la 1.82.0 en archivos de Android, iOS y documentación web.
- En Vulkan se corrigió el manejo de imágenes YUV de tamaño impar (usadas en video externo).
- En Android se validan mejor las imágenes de hardware externo (AHB) y, si fallan, se usa una textura de respaldo en blanco.
- En gltfio se rechazan tipos de primitiva no soportados en modelos 3D (por ejemplo, LINE_LOOP, TRIANGLE_FAN).
- Se agregaron pruebas automáticas para el fallback de imágenes externas y el staging YUV en Vulkan.
- Se simplificó la compilación: se quitó la opción de tipo estéreo para muestras y se usa una sola opción `FILAMENT_ENABLE_MULTIVIEW`.

Suposiciones (sin confirmar):
- Que la versión liberada es 1.83.0, porque un archivo de notas menciona v1.83.0 aunque otros archivos dicen 1.82.0.
- Que todos los cambios funcionan por igual en todas las plataformas listadas.

## Cosas útiles
- Motor de renderizado 3D gratis de Google.
- Código de ejemplo en C++ para integrar gráficos en Android, iOS, escritorio y web.
- Pruebas reutilizables en C++: `test_VulkanExternalImageFallback.cpp` y `test_VulkanYuvStaging.cpp`.
- Scripts de compilación (`build.sh`) y configuración CMake.

## Avisos
- Requiere conocimientos de C++ y gráficos 3D (OpenGL, Vulkan, Metal, WebGPU).
- No es una herramienta de IA ni de conectores a APIs; es solo para gráficos 3D.
- Si usas código antiguo con estéreo "instanced", debes cambiarlo a multiview o desactivar el estéreo.
- Metal no soporta estéreo en esta versión.
- Algunas funciones de Vulkan requieren compilar Filament con `FILAMENT_ENABLE_MULTIVIEW`.
- El material revisado no muestra costos ni licencia explícita.

## ¿Sirve para sus proyectos?
No. Sus proyectos son de IA gratis, conectores a APIs, apps web y automatizaciones. Filament es un motor de gráficos 3D, no sirve para crear modelos de IA, conectar APIs ni automatizar tareas web. Solo sería útil si necesitan renderizar modelos 3D en una aplicación.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
