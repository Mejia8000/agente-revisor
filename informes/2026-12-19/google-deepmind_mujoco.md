# google-deepmind/mujoco

_Se revisaron los cambios: 15 commits, 50 archivos._

EN UNA LÍNEA: MuJoCo es un simulador de física de código abierto con nuevas texturas procedurales, mejoras en identificación de sistemas y correcciones para Python 3.11 y contactos.
UTILIDAD: alta

## Qué es
Hecho: MuJoCo es un simulador de física de propósito general para dinámica de múltiples articulaciones con contacto.
Hecho: El repositorio es google-deepmind/mujoco y tiene 19 082 estrellas.
Hecho: El material muestra cambios hasta una versión etiquetada 4.2.0 (fecha 16 de diciembre de 2026 en el changelog).
Hecho: Incluye motor en C++, bindings para Python, ejemplos de texturas, documentación XML y soporte para web (WASM y live.mujoco.org).
Suposición: Es apto para uso en producción sin errores graves (sin confirmar).

## Qué cambió
Hecho: Se agregaron texturas procedurales con rampas de color multi-parada (atributos colors y stops) en espacio Oklab.
Hecho: Se agregó la marca mark="contour" para dibujar líneas de contorno en texturas.
Hecho: Se agregaron atributos hflip, vflip, nchannel y embed para texturas.
Hecho: Se corrigió la importación de filament.renderer en Python 3.11 (antes usaba collections.abc.Buffer, disponible solo desde Python 3.12).
Hecho: Se corrigió el subsampling de contactos cuando hay más de 50 contactos por par en parches planos.
Hecho: Se corrigieron problemas en mujoco.sysid.optimize (verbose, bounds infinitos, residuales no finitos).
Hecho: Se reescribió el generador de bindings de Python para usar tablas y se eliminó la dependencia de Eigen en esos bindings.
Hecho: Se agregó el módulo python/mujoco/studio/imgui_widgets.py con helpers de Dear ImGui para MuJoCo Studio.
Hecho: Se agregaron modelos de ejemplo: model/texture/color_ramps.xml, cube_ramps.xml y skybox_sunset.xml.
Hecho: Se actualizó la documentación XML de texturas y el esquema MJCF.
Suposición: Todos los cambios están estables y listos para usar (sin confirmar).

## Cosas útiles
Hecho: Ejemplos XML reutilizables en model/texture/ (color_ramps.xml, cube_ramps.xml, skybox_sunset.xml).
Hecho: Ejemplos abiertos en el navegador mediante live.mujoco.org.
Hecho: Módulo Python imgui_widgets.py para crear interfaces en MuJoCo Studio.
Hecho: Bindings de Python actualizados para manipular especificaciones del modelo (specs).
Hecho: Código fuente del motor y pruebas unitarias incluidas en el repositorio.
Suposición: Los ejemplos de texturas se pueden copiar y modificar sin problemas legales adicionales (sin confirmar).

## Avisos
Hecho: Algunas correcciones requieren Python 3.11 o superior.
Hecho: Las texturas de tipo cubo y skybox procedurale deben tener 3 canales.
Hecho: El atributo colors requiere al menos 2 triples RGB (6 valores) y los valores deben estar entre 0 y 1.
Hecho: El atributo stops debe tener la misma longitud que colors y ser no decreciente.
Hecho: Al menos un archivo (imgui_widgets.py) muestra licencia Apache 2.0; el material no especifica la licencia completa del repositorio.
Suposición: No hay costos de uso porque es código abierto (sin confirmar).
Suposición: Los cambios en los bindings internos de Python no rompen proyectos existentes (sin confirmar).

## ¿Sirve para sus proyectos?
Sí. Por qué: es gratuito, tiene bindings de Python, ejemplos de texturas reutilizables y soporte para web y automatización. Aunque no es un modelo de IA ni un conector a APIs de IA, sirve para simulación física y generación de datos en proyectos personales de IA, robótica y apps web.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
