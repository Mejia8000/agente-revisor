# google-deepmind/mujoco

_Se revisaron los cambios: 14 commits, 74 archivos._

EN UNA LÍNEA: MuJoCo es un simulador de física que se actualizó con mejoras en colisiones de objetos flexibles, cámaras USD, modo sueño y su visor web.

UTILIDAD: alta

## Qué es
Hechos (lo que muestra el material):
- MuJoCo es un simulador de física de propósito general para dinámica multi-articulada con contacto.
- El repositorio google-deepmind/mujoco tiene 18.689 estrellas.
- Incluye simulador, bindings de Python, visor web Studio y soporte para objetos deformables llamados "flexes".
- Algunos archivos de prueba incluyen encabezado de licencia Apache 2.0.

Suposiciones (sin confirmar):
- Ninguna en esta sección.

## Qué cambió
Hechos (lo que muestra el material):
- Se corrigió el problema de valores NaN obsoletos en Newton denso, relleno de Jacobiano y modo sueño.
- El decodador USD ahora importa cámaras UsdGeomCamera, incluyendo resolución, tipos de salida, modo de seguimiento, objetivo, distancia interpupilar, proyección y coeficientes de distorsión.
- Se corrigió la colisión de caja contra triángulos flexibles 2D; antes podía faltar contacto, devolver normal invertida o crear contactos falsos. Ahora genera un parche de contacto con varios puntos.
- Se optimizó la cinemática de objetos flexibles (mj_flexInterpVert, flexelem_aabb, reajuste dinámico de BVH).
- Se agregó model/flex/README.md que indexa todos los modelos de ejemplo de flexes con imágenes previas y enlaces al visor en vivo.
- Se corrigieron problemas de compilación con MSVC para los bindings de Python de MuJoCo.
- El visor web Studio ahora transmite y renderiza lotes de simulación, sincroniza el tema en ambas direcciones y muestra la barra de estado de Studio en la barra inferior del navegador.
- Se agregó soporte para objetos "dormidos" (sleep) en el solucionador para evitar que datos obsoletos dañen la factorización.

Suposiciones (sin confirmar):
- Los cambios en colisiones de cajas y triángulos flexibles pueden cambiar el comportamiento de modelos existentes.
- El modo sueño mejora el rendimiento en simulaciones con muchos objetos quietos.

## Cosas útiles
- model/flex/README.md: documentación y ejemplos de varillas, cables, telas, conchas, sólidos, grippers y mecanismos flexibles.
- Enlaces al visor en vivo (live.mujoco.org) para abrir modelos directamente en el navegador.
- Bindings de Python de MuJoCo.
- Decodador USD con soporte para cámaras (MjcCameraAPI).
- Visor web Studio con barra de estado, temas y entrada de ratón ajustada al área de la escena.
- Código fuente en C++ y Python reutilizable para colisiones, solucionador y visor.

## Avisos
Hechos (lo que muestra el material):
- Algunos cambios en contacto de objetos flexibles pueden cambiar el comportamiento de modelos existentes (se menciona en el changelog).
- La compilación en MSVC requiere opciones específicas en CMake.
- No se mencionan costos de uso en el material proporcionado.

Suposiciones (sin confirmar):
- No se puede confirmar que el uso sea completamente gratuito para todos los casos sin revisar la licencia principal del repositorio.
- Los cambios en el solucionador pueden requerir pruebas de regresión en proyectos existentes.

## ¿Sirve para sus proyectos?
Sí. Sirve para proyectos personales con IA gratis, apps web y automatizaciones porque ofrece bindings de Python, visor web gratuito, ejemplos de modelos flexibles y conexión a APIs. Se recomienda probar los cambios en colisiones y modo sueño antes de usarlo en simulaciones existentes.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
