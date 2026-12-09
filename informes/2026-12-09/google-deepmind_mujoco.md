# google-deepmind/mujoco

_Se revisaron los cambios: 6 commits, 28 archivos._

EN UNA LÍNEA: MuJoCo es un simulador de física general que recibió correcciones de errores, mejoras de velocidad en rayos y cambios en su caché de mallas y documentación.

UTILIDAD: media

## Qué es
- MuJoCo (Multi-Joint dynamics with Contact) es un simulador de física de propósito general para cuerpos con múltiples articulaciones y contacto.
- El repositorio es google-deepmind/mujoco y tiene 18 830 estrellas.
- Incluye código en C/C++, bindings para Python, bindings para ImGui en Python, bindings para WebAssembly (Wasm), documentación XML y pruebas.

## Qué cambió
- Se corrigió un cierre inesperado (crash) en `mju_QP` cuando un multiplicador superaba 1e30.
- Se corrigieron problemas en la caché de archivos de malla: claves repetidas y actualizaciones ignoradas cuando el timestamp era igual.
- El trazado de rayos sobre mallas (`mj_rayMesh`) es unos 15-20 % más rápido gracias a poda por distancia en BVH y recorrido near-child-first; también se corrigieron fallos en rayos rasantes.
- Se corrigió el manejo de `p_open=None` en los bindings de Python para ImGui (`Begin` y `BeginPopupModal`).
- El atributo `solmix` (eliminado en la versión 4.1.0) ahora se acepta y se ignora para no romper archivos antiguos; se eliminará por completo en una versión futura.
- Se agregó el campo `needhull` a `mjsMesh` para pedir compilación de casco convexo (`mesh_graph`) en mallas que no se usan en colisión al compilar, sin cambiar la inercia de la malla.
- Se actualizó la documentación XML y los esquemas para reflejar lo anterior.
- Se agregaron pruebas para rayos, solver QP, caché y mallas.

## Cosas útiles
- API de trazado de rayos: `mj_rayMesh`, `mj_ray`, `mj_multiRay`.
- API de optimización: `mju_QP`.
- Bindings de Python para MuJoCo y para ImGui.
- Bindings para WebAssembly (Wasm).
- Ejemplos de código reutilizables en las pruebas del repositorio (tests en C++ para rayos, solver QP, caché y mallas).
- Documentación XML de atributos y esquema MJCF.
*Nota: el material no confirma que estas herramientas sean gratuitas.*

## Avisos
- `solmix` está obsoleto: se acepta por compatibilidad pero se ignora y no se guarda; se eliminará en una versión futura (riesgo de compatibilidad si se usa en archivos XML nuevos).
- Los cambios en la caché de mallas pueden afectar cómo se cargan y reutilizan los assets.
- No se menciona la licencia en el material revisado (sin confirmar).
- No se mencionan costos en el material revisado (sin confirmar).
- No se detallan requisitos de sistema ni de instalación en el material revisado (sin confirmar).
- El uso en apps web mediante Wasm no está confirmado como listo para producción (sin confirmar).

## ¿Sirve para sus proyectos?
No. Es un simulador de física, no una herramienta de inteligencia artificial ni un conector a APIs de IA. Aunque tiene bindings de Python y Wasm, el material no confirma que sea gratuito ni que esté listo para apps web o automatizaciones sin trabajo adicional.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
