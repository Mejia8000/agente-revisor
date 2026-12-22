# google-deepmind/mujoco

_Se revisaron los cambios: 11 commits, 59 archivos._

EN UNA LÍNEA: MuJoCo agregó una superposición de alambre translúcido, una barra de reproducción en Studio y mejoras en colisiones de terreno y formas convexas.

UTILIDAD: media

## Qué es
MuJoCo es un simulador de física de propósito general para dinámica de múltiples cuerpos con contacto, desarrollado por Google DeepMind. El repositorio público tiene 19 173 estrellas. Incluye motor de física, renderizado (OpenGL y Filament), aplicación Studio, bindings para Python, C#, WASM y Unity, y soporte para MJX (JAX) y MuJoCo Warp.

## Qué cambió
- Se agregó la opción "Wire Overlay" (mjRND_WIREFRAME_OVERLAY) para dibujar aristas de alambre translúcidas sobre geometría sombreada en OpenGL clásico y Filament.
- Se reemplazó la barra de herramientas y los controles de simulación de Studio por una barra de reproducción (playbar) en la parte inferior (View > Playbar).
- Se dividió la detección de colisiones estrecha de heightfield (terreno) en dos kernels: escaneo y resolución, en MJX-JAX y MuJoCo Warp.
- Se agregó OverflowType.HFIELD para detectar desbordamiento en colisiones de heightfield.
- Se estabilizó la subdistancia de CCD y la proyección de plano.
- Se evitó que el testigo de EPA se extienda fuera del casco convexo en C.
- Se omitió la normalización de dirección para mapas de soporte discretos en GJK y EPA.
- Se protegió contra vectores de longitud cero al calcular rotación.
- Se agregaron pruebas nuevas para colisiones de heightfield rotadas, límites de casco convexo, soporte discreto, testigo de EPA y superposición de alambre.
- Se desactivó LTO en pruebas de C++ y dependencias de terceros no centrales (abseil, gtest, benchmark, dear_imgui, filament, glfw, implot, libwebp, sdl2).
- Se actualizaron bindings de Python, C#, WASM y Unity para la nueva bandera de renderizado y el nuevo enum.
- Se unificó la configuración INI en Studio con los flags --ini_path y --default_ini_path.

## Cosas útiles
- Código fuente disponible en repositorio público (sin confirmar si es totalmente gratis o bajo qué licencia).
- API de renderizado con mjrfWireframeOpts y mjrWireframeMode.
- Ejemplo de escena en testdata/wireframe_overlay.xml.
- Bindings para Python, C#, WASM y Unity.
- Pruebas de código reutilizables para colisiones y renderizado.

## Avisos
- Requiere CMake y un compilador C++ para compilar desde código fuente.
- Requiere dependencias de terceros como Filament, SDL2 y GLFW (algunas se descargan automáticamente).
- MJX depende de JAX y Python (sin confirmar si es obligatorio para el uso básico de MuJoCo).
- No se muestra la licencia en el material revisado (sin confirmar).
- No se mencionan costos en el material revisado (sin confirmar).
- El cambio de barra de herramientas a playbar en Studio puede cambiar el flujo de trabajo de algunos usuarios (sin confirmar).

## ¿Sirve para sus proyectos?
Sí, si sus proyectos personales con IA necesitan simulación física realista (por ejemplo, modelos que interactúan con entornos físicos o conectores a APIs de simulación). No es necesario para apps web simples ni automatizaciones que no involucren movimiento o contacto físico.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
