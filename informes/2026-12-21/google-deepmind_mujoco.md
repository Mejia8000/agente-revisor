# google-deepmind/mujoco

_Se revisaron los cambios: 31 commits, 134 archivos._

EN UNA LÍNEA: MuJoCo es un simulador de física de propósito general, de código abierto (Apache 2.0), con enlaces de Python, visor web y nuevas herramientas de captura y anotación de pantallas.

UTILIDAD: media

## Qué es
- Repositorio: google-deepmind/mujoco.
- Descripción del material: simulador de física de propósito general para dinámica multicorpo con contacto.
- Estrellas: 19,139.
- Licencia: Apache 2.0 (visible en los encabezados de los archivos fuente, por ejemplo `prompt_composer.py` y `web_client_screenshot.cc`).

## Qué cambió
- Texturas: nueva opción `embed="raw"` y valor `mjEMBED_RAW`; campo `tex_datanum` en `mjModel`; `mj_loadTexture` ahora recibe un parámetro `mjtSize* nbytes` y devuelve texturas KTX con ancho y alto igual a 0. Cambio rotundo en la API.
- Estudio: superposición del visor con cámara, alineación y alternantes; API de captura de capturas de pantalla (`Viewer.request_screenshot`, `ScreenshotEvent`); complemento `PromptComposerPlugin` para capturar, recortar y anotar secuencias; sección transversal SDF con textura; configuración INI unificada.
- Física: contacto multicontacto y proyección exterior de campos de altura en MuJoCo Warp; corrección del escalado `Jdot*v` para restricciones connect/weld con integrador discreto (puede cambiar trayectorias de modelos existentes); correcciones de precisión en colisiones cápsula/esfera y muestreo de contactos.
- Python: VFS y carga de mallas aceptan protocolo de búfer de Python (`bytes`, `bytearray`, `memoryview`, NumPy); serialización `pickle` de `MjModel`/`MjData` ahora usa búfer de bytes directo; devoluciones de llamada reescritas con bloqueo por rayas y contexto de subproceso activo.
- Rendimiento: estructuras perezosas, objetos PyObjects en caché sin bloqueos, aristas de alambre deduplicadas (reduce líneas 50-67%), rutas rápidas para matrices dispersas.

## Cosas útiles
- Código gratuito bajo licencia Apache 2.0.
- API de Python para cargar modelos, simular y leer datos.
- Ejemplos reutilizables: `PromptComposerPlugin(output_dir=...)`, `viewer.request_screenshot(include_ui=False)`, `mj_loadTexture(model, id)`, VFS con `vfs["name"] = data` usando búferes de Python.
- Módulo `prompt_composer` (sin interfaz gráfica) que depende solo de la biblioteca estándar de Python y NumPy.
- Visor web con captura de pantallas (borde máximo 1920 px).

## Avisos
- Cambio rotundo: `mj_loadTexture` requiere el nuevo argumento `nbytes`; `embed="true"` en KTX ahora es error de compilación (usar `embed="raw"` o `embed="auto"`).
- Modelos existentes con integrador `discrete` y restricciones connect/weld pueden cambiar sus trayectorias (sin confirmar el alcance exacto en cada modelo, pero el material advierte que pueden cambiar).
- Requiere C++20 para compilar desde fuente; los enlaces de Python requieren NumPy (inferido del código de compilación y enlaces).
- Límite web: capturas escaladas a 1920 px, tiempo de espera de 10 segundos, máximo 16 capturas pendientes.
- No se mencionan costos; al ser Apache 2.0 se asume sin costo (sin confirmar si hay costos ocultos de servicios asociados, pero el material no los menciona).
- Cambios en C++ de colisiones y restricciones pueden afectar simulaciones existentes.

## ¿Sirve para sus proyectos?
Sí, utilidad media. Es gratuito y tiene API de Python más visor web, útil para automatizaciones y apps web que necesiten simulación física o capturas de escenas 3D. No es una biblioteca de IA ni un conector de APIs, así que solo aplica si sus proyectos personales necesitan física de robots o entornos simulados.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
