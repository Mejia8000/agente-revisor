# NVIDIA/cosmos

_Se revisaron los cambios: 1 commits, 23 archivos._

EN UNA LÍNEA: NVIDIA actualizó Cosmos para que sus escenas de conducción se puedan renderizar también sin tarjeta gráfica NVIDIA, usando software en Mac o Linux.
UTILIDAD: baja

## Qué es
Hechos:
- Cosmos es una plataforma abierta de NVIDIA con modelos, datos y herramientas para crear IA física (robots, autos autónomos, infraestructura inteligente).
- El repositorio tiene 12.693 estrellas en GitHub.
- Este cambio es un solo commit (PR #466).

## Qué cambió
Hechos:
- Se agregó una prueba automática en GitHub Actions que renderiza una escena incluida usando Mesa llvmpipe (gráficos por software en Linux) y sube los frames como archivo.
- Se agregó la opción `gl_backend` con valores `auto`, `egl` o `cgl`. Por defecto es `auto`: usa EGL en Linux y CGL en macOS.
- El código de renderizado ahora acepta esa opción en lugar de exigir siempre EGL de NVIDIA.
- El procesamiento de LiDAR ahora usa la CPU si no hay GPU NVIDIA disponible (antes usaba siempre `cuda`).
- Se agregaron pruebas nuevas: una para el backend gráfico, otra de regresión visual que compara frames renderizados con imágenes de referencia, y una para profundidad LiDAR con cámaras pinhole y ftheta.
- Se agregaron 9 imágenes de referencia (goldens) de una escena de ejemplo.
- La documentación ahora dice que el renderizado de producción requiere tarjeta NVIDIA, pero que para pruebas se puede renderizar sin ella (más lento y con posibles diferencias de un píxel en los bordes).

Suposiciones (sin confirmar):
- Que este cambio permita usar el proyecto en computadoras Mac sin tarjeta NVIDIA (el material menciona CGL para macOS, pero el cambio de CI que se muestra solo instala librerías de Linux).
- Que el renderizado por software sea práctico para uso diario (el material advierte que es mucho más lento).

## Cosas útiles
- Código de ejemplo para renderizar escenas de conducción (mapas, líneas de tráfico, LiDAR, cajas de objetos).
- Prueba de regresión visual reutilizable (`render_regression_test.py`).
- Opción `gl_backend: auto` en `render.yaml` para elegir el motor gráfico.
- Uso automático de CPU o GPU en PyTorch para LiDAR.
- Los archivos nuevos de prueba usan la licencia OpenMDW-1.1.

## Avisos
Hechos:
- El renderizado de producción requiere tarjeta NVIDIA, librerías OpenGL/EGL y FFmpeg con codificación H.264.
- Para el renderizado por software en Linux se deben instalar paquetes del sistema (libegl1, libegl-mesa0, libgl1, libgl1-mesa-dri).
- Renderizar sin GPU NVIDIA es mucho más lento y puede diferir en un píxel en bordes suavizados.
- Las pruebas de renderizado son opt-in: requieren definir `RUN_RENDER_TESTS=1`.
- La documentación menciona Python 3.11 o superior y Linux.

Suposiciones (sin confirmar):
- Que funcione en Windows (no se menciona en el material).
- Que no haya costos de uso (el código es abierto, pero el buen rendimiento depende de hardware NVIDIA).

## ¿Sirve para sus proyectos?
No. Este repositorio está enfocado en IA física para robots y vehículos autónomos, no en conectores de APIs, modelos propios de lenguaje, apps web ni automatizaciones. Además, el renderizado útil depende de una tarjeta NVIDIA; sin ella es lento y limitado.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
