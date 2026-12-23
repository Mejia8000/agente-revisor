# google-deepmind/mujoco

_Se revisaron los cambios: 12 commits, 48 archivos._

EN UNA LÍNEA: MuJoCo es un simulador de física de propósito general que recibió mejoras de rendimiento, nuevas texturas y correcciones en su sistema de identificación de modelos.
UTILIDAD: baja
## Qué es
MuJoCo es un simulador de física para dinámica de múltiples articulaciones con contacto. Se usa para simular robots, objetos y entornos físicos. Tiene versiones para C++ y Python, y una aplicación llamada Studio para visualizar y editar simulaciones.
## Qué cambió
- Se quitó la dependencia abseil-cpp de los enlaces de Python.
- Se movieron los controles de ruido de simulación a la sección Control de la interfaz.
- Los modelos con árboles de articulaciones anchos se quedan en el solucionador principal (world solver).
- En mujoco.sysid se reusa el último residuo para calcular Jacobianos más rápido.
- En MuJoCo Warp se escala la tolerancia de visibilidad del horizonte EPA.
- Se corrigió un retraso de un paso de tiempo en los sensores simulados de mujoco.sysid.
- Se reusan filas temporales por hilo en la detección de colisiones de campos de altura.
- La tecla W ahora cambia entre modos de alambre (wireframe) en Simulate y Studio.
- Se quitaron llamadas innecesarias a MjSpec.copy() en reportes de video de mujoco.sysid.
- Se quitaron banderas de verificación sin usar en módulos de señales de mujoco.sysid.
- Se dejó de filtrar tipos de Eigen a través de errors.h.
- Se agregó optimización PGO para versiones pre-compiladas de Windows (~6% más rápido, ~8% más pequeño).
- Se agregó soporte para partículas flexibles de 0 dimensiones.
- Se agregó mj_wake para despertar objetos dormidos en la simulación.
- El solucionador PGS es ~1.8-2.5% más rápido en precisión doble.
- Se agregaron 12 texturas procedimentales (perlin, ondas, ladrillos, cráteres, etc.) y controles de color y contorno.
- Se agregó Wire Overlay para dibujar bordes de alambre sobre geometría sombreada.
- Se pueden incrustar bytes de archivo directamente en texturas (embed="raw").
- Studio tiene una barra de reproducción inferior, un overlay superior izquierdo con cámara, configuración unificada en ~/.mujoco_studio.ini, visualización de sección transversal SDF, capturas de pantalla y un plugin para anotar secuencias de imágenes (PromptComposerPlugin).
- Los enlaces de Python son más rápidos: llamadas hasta 8 veces más rápidas, importación más rápida, carga sin copia de buffers y guardado más rápido.
- Se corrigieron varios errores en mujoco.sysid (mutación de especificaciones, alineación de sensores por nombre, intervalos de confianza, mensajes de error, etc.).
- Se corrigieron errores de renderizado, importación en Python 3.11, contactos en campos de altura y exportación a USD.
## Cosas útiles
- Enlaces de Python listos para usar (mujoco).
- Ejemplos de modelos en carpetas como model/texture/ y model/flex/ (por ejemplo, pour.xml y sand_castle.xml).
- Aplicación Studio con interfaz visual para editar y ver simulaciones.
- WebViewer y NativeViewer para capturas de pantalla (sin confirmar que funcionen directamente en apps web del usuario).
- Complemento PromptComposerPlugin para capturar y anotar secuencias de imágenes y exportar PNG y prompts.
- Código de ejemplo en doc/programming/samples.rst.
## Avisos
- El material no menciona licencia ni costos (sin confirmar si es gratuito para todos los usos).
- Requiere conocimientos de programación en C++ o Python y de física de simulación.
- Algunos cambios afectan la compatibilidad: por ejemplo, mj_loadTexture ahora requiere un parámetro adicional, y el archivo de configuración de Studio cambió de ~/.mujoco.ini a ~/.mujoco_studio.ini.
- Las trayectorias existentes con PGS pueden cambiar ligeramente por la actualización del solucionador.
- Los cambios de rendimiento están medidos en casos específicos y pueden no aplicarse a todos los proyectos (sin confirmar mejora general).
- No es una herramienta de inteligencia artificial ni un conector de APIs (sin confirmar utilidad para esos fines específicos).
## ¿Sirve para sus proyectos?
No. MuJoCo es un simulador de física, no una herramienta de inteligencia artificial ni un conector de APIs. Sus proyectos mencionan IA gratis, conectores a APIs, modelos propios, apps web y automatizaciones; este repositorio no está diseñado para esos fines, aunque tenga enlaces de Python y un visor web (sin confirmar que se adapte fácilmente a automatizaciones o apps web sin trabajo adicional).

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
