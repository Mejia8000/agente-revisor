# google-deepmind/mujoco

_Se revisaron los cambios: 6 commits, 10 archivos._

EN UNA LÍNEA: MuJoCo, un simulador de física de Google DeepMind, recibió mejoras de velocidad, correcciones de errores y cambios en el manejo de materiales y contacto para archivos USD.

UTILIDAD: baja

## Qué es
- MuJoCo es un simulador de física de propósito general para dinámica de múltiples articulaciones con contacto.
- Es un repositorio público de Google DeepMind en GitHub con 19 044 estrellas.
- El material muestra cambios de una versión futura que aún no se ha liberado.

## Qué cambió
Hechos:
- Se documentó que las versiones pre-compiladas para Windows usarán optimización Clang IR PGO, con aproximadamente 6 % más de velocidad en la simulación y un archivo mujoco.dll aproximadamente 8 % más pequeño.
- Se agregó soporte para textura en campos de altura (hfield) mediante mjsHField.texture.
- Se corrigió un error en mujoco.sysid: apply_param_modifiers_spec ya no modifica el MjSpec del llamador y save_results guarda los parámetros identificados, no el spec inicial.
- Se dejó de convertir newton:contactAdhesion (una distancia) a geom.adhesion (una fuerza) en el decodificador y exportador OpenUSD, porque las unidades no son compatibles (issue 3472).
- Se eliminó el token newtonContactAdhesion y su escritura en el exportador MJCF a USD.
- En Python, MjSpec.from_string ahora acepta assets como bytes, bytearray o texto sin hacer una copia temporal innecesaria al construir el sistema de archivos virtual (VFS).
- En sysid, la función move_off_bound ahora mueve valores hacia adentro cuando hay un límite finito solo en un lado (por ejemplo, solo mínimo o solo máximo).
- Se reescribió el código del motor de colisión SDF (octree) para buscar la hoja que contiene un punto, calcular distancia y gradiente juntos, y usar una pista de nodo inicial para acelerar la fase narrowphase de contacto sin perder precisión.
- Se agregaron y actualizaron pruebas para los cambios anteriores.

Suposiciones (sin confirmar):
- Que la mejora de velocidad del 6 % en Windows se nota en proyectos reales.
- Que la reescritura del motor de colisión no causa errores en simulaciones existentes.

## Cosas útiles
- Ejemplo de código Python en specs_test.py: pasar un archivo mesh.obj como bytes, bytearray o texto a spec.assets y compilarlo con spec.compile().
- Código en specs_wrapper.cc: cómo leer assets de Python sin copiar el buffer dos veces (útil para integraciones Python con C++).
- Código en parameter.py: lógica para mover valores dentro de límites unilaterales en procesos de identificación de sistemas (sysid).
- Funciones en engine_collision_sdf.c: búsqueda optimizada de octree SDF y proyección de superficie (avanzado, lenguaje C).
- APIs mencionadas: mujoco.MjSpec, mujoco.sysid, mujoco.dll (versiones de Windows).

## Avisos
- Los cambios descritos pertenecen a una versión que aún no se ha liberado.
- Algunas mejoras de rendimiento son específicas de versiones pre-compiladas para Windows.
- El cambio en USD puede afectar archivos que usaban newton:contactAdhesion como fuerza; ahora se ignora ese mapeo.
- Licencia: no se indica en el material proporcionado.
- Costos: no se indican en el material proporcionado.
- Riesgos: modificar límites unilaterales en sysid puede cambiar los resultados de ajuste de parámetros; la refactorización del motor de colisión no tiene evidencia de regresiones en este material (sin confirmar).

## ¿Sirve para sus proyectos?
No. Los proyectos mencionados (IA gratis con conectores a APIs, modelos propios, apps web y automatizaciones) no usan directamente un simulador de física como MuJoCo, a menos que el proyecto incluya simulación de robots o entornos físicos, lo cual no se indica en el material. No es una API de IA ni una herramienta para automatización web.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
