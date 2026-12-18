# google-deepmind/mujoco

_Se revisaron los cambios: 26 commits, 155 archivos._

EN UNA LÍNEA: MuJoCo es un simulador de física de código abierto que agregó funciones para despertar objetos, partículas 0D con adhesión, secciones SDF y cambios en su API de renderizado y Python.

UTILIDAD: media

## Qué es
- MuJoCo es un simulador de física de propósito general para dinámica con contacto (hecho del material).
- Es desarrollado por Google DeepMind (hecho).
- El repositorio tiene 19,077 estrellas (hecho).
- Incluye enlaces para Python y C++ (hecho).
- Los archivos nuevos mostrados tienen licencia Apache 2.0 (hecho).
- (sin confirmar) Es adecuado para proyectos de robótica o IA que necesiten simulación física realista.

## Qué cambió
- Se agregó la función `mj_wake` para despertar objetos dormidos en la simulación en el siguiente paso de posición (hecho).
- Se agregaron partículas 0D (`dim="0"`) con colisión de esfera y adhesión tipo Mohr-Coulomb (hecho).
- Se cambió la API de renderizado: ahora se usa `mjrfRenderOpts` por solicitud y se eliminaron funciones antiguas como `mjrf_configureSceneFromModel` y `mjrf_setSceneMsaa` (hecho).
- Se renombró `mjVIS_SDFITER` a `mjVIS_SDF` y se agregó visualización de sección transversal SDF con eje, posición y opacidad (hecho).
- El solucionador PGS es un poco más rápido (~1.8 % a 2.5 %) (hecho).
- Se agregó el ejemplo `sand_castle.xml` y soporte para partículas 0D en MJWarp/GPU (hecho).
- En Python, `sysid.SignalTransform` ahora usa `target="predicted"` por defecto en lugar de `"both"` (hecho).
- Se eliminó el alias `websockets` de la construcción de PyPI (hecho).
- (sin confirmar) Estos cambios requieren saber programar en C++ o Python para usarlos.
- (sin confirmar) El rendimiento de GPU reportado en H100 no se garantiza en otro hardware.

## Cosas útiles
- Función `mj_wake` para C y Python (hecho).
- Ejemplos de modelos: `pour.xml` y `sand_castle.xml` (hecho).
- Bindings de Python para MuJoCo (hecho).
- Ejemplo de código `filament_multiopts.py` para renderizado con varias opciones (hecho).
- Visualización de secciones SDF en MuJoCo Studio (hecho).
- Código bajo licencia Apache 2.0, gratis para usar (hecho de los encabezados de archivo).

## Avisos
- Hay cambios que rompen la compatibilidad con versiones anteriores (breaking changes) en renderizado y `sysid` (hecho).
- No es una herramienta para crear apps web ni conectores de API por sí sola (sin confirmar).
- Algunos límites de buffers en MJWarp pueden necesitar ajuste manual, como `nconmax`, `njmax` y `njmax_nnz` (hecho del material).
- No se mencionan costos de licencia, pero el hardware GPU usado en los benchmarks (H100) es caro (sin confirmar que sea necesario para usar el software).

## ¿Sirve para sus proyectos?
- No. Sus proyectos son personales con IA gratis, conectores a APIs, apps web y automatizaciones. MuJoCo es un simulador de física, no un conector de APIs ni una herramienta para apps web. Solo sería útil si sus proyectos de IA necesitan simulación física realista (sin confirmar que sea su caso).

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
