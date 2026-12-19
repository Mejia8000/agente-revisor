# google-deepmind/mujoco

_Se revisaron los cambios: 6 commits, 84 archivos._

EN UNA LÍNEA: MuJoCo agregó texturas procedimentales, viscosidad para partículas y mejoras en simulación de objetos blandos y recarga de plugins.
UTILIDAD: alta

## Qué es
Hechos:
- MuJoCo es un simulador de física de propósito general para dinámica de múltiples cuerpos con contacto.
- El repositorio google-deepmind/mujoco tiene 19,099 estrellas.
- Se agregaron 12 texturas procedimentales integradas: perlin, waves, pyramid, ramp, dome, voronoi, voronoiedge, voronoicell, dunes, brick, craters y uniform.
- Se agregaron modificadores para texturas: warp, clip, power, levels, softness, invert, params, frequency y seed.
- Se agregó viscosidad SPH para flexes de 0D (partículas) en MuJoCo C y MuJoCo Warp.
- Se agregó soporte per-flex IPC (`<contact ipc="true"/>` / `flex_ipc`) para flexes 2D en MJWarp, incluyendo escenas mixtas con IPC y nativo-EFC.
- Se agregaron modelos de ejemplo en `model/texture/` (procedural_builtins.xml, procedural_modifiers.xml, perlin_cubemap.xml).
- Se actualizó la documentación de referencia XML, esquema, unidades y changelog.
- Se mejoró el hot-reload de plugins de Studio: se pueden vigilar módulos Python externos y los errores de handlers se aíslan y reportan con `ReloadStatusEvent` que incluye el campo `handler`.
- Se agregaron pruebas de unidad para viscosidad de partículas, texturas procedimentales y escritura XML.

Suposiciones:
- Ninguna confirmada en el material.

## Qué cambió
Hechos:
- Documentación: `doc/XMLreference.rst`, `doc/XMLschema.rst`, `doc/XMLunits.rst`, `doc/changelog.rst`, `doc/mjwarp/index.rst`, `doc/skills/deformables/SKILL.md`, `doc/skills/deformables/references/mjwarp.md`, `doc/skills/studio/SKILL.md`, `doc/studio/python_plugins.rst`.
- Código fuente C y C++: `include/mujoco/mjdata.h`, `include/mujoco/mjmodel.h`, `include/mujoco/mjspec.h`, `include/mujoco/mjspecmacro.h`, `include/mujoco/mjxmacro.h`, `src/engine/engine_core_util.c`, `src/engine/engine_core_util.h`, `src/engine/engine_derivative.c`, `src/engine/engine_io.c`, `src/engine/engine_island.c`, `src/engine/engine_memory.h`, `src/engine/engine_metric.c`, `src/engine/engine_passive.c`, `src/engine/engine_passive.h`, `src/user/user_flexcomp.cc`, `src/user/user_init.c`, `src/user/user_model.cc`, `src/user/user_objects.cc`, `src/user/user_objects.h`, `src/xml/xml_native_reader.cc`, `src/xml/xml_native_writer.cc`, `studio/ux/gui_spec.cc`.
- Código Python de MuJoCo y Studio: `python/mujoco/functions.cc`, `python/mujoco/introspect/enums.py`, `python/mujoco/introspect/structs.py`, `python/mujoco/specs_test.py`, `python/mujoco/studio/hot_reload.py`, `python/mujoco/studio/hot_reload_utils.py`, `python/mujoco/studio/launch_native.py`, `python/mujoco/studio/launch_web.py`, `python/mujoco/studio/messages.py`, `python/mujoco/studio/plugin_registry.py`, `python/mujoco/studio/viewer.py`, `python/mujoco/studio/viewer_handle.py`, `python/mujoco/studio/viewer_protocol.py`.
- Código MJWarp: `mjx/mujoco/mjx/third_party/mujoco_warp/_src/collision_continuous.py`, `collision_flex.py`, `derivative.py`, `forward.py`, `inverse.py`, `io.py`, `ipc.py`, `island.py`, `passive.py`, `sleep.py`, `smooth.py`, `solver.py`, `types.py`, `mjx/warp/collision_driver.py`, `mjx/warp/forward.py`, `mjx/warp/types.py`.
- Modelos de ejemplo nuevos: `model/texture/perlin_cubemap.xml`, `model/texture/procedural_builtins.xml`, `model/texture/procedural_modifiers.xml`.
- Bindings: `unity/Runtime/Bindings/MjBindings.cs`, `wasm/codegen/generated/bindings.cc`, `wasm/codegen/generated/bindings.h`, `wasm/codegen/generators/constants.py`.
- Pruebas: `test/engine/engine_io_test.cc`, `test/engine/engine_passive_test.cc`, `test/engine/engine_sleep_test.cc`, `test/user/user_flex_test.cc`, `test/user/user_model_test.cc`, `test/user/user_objects_test.cc`, `test/xml/xml_native_writer_test.cc`.

Suposiciones:
- Ninguna confirmada en el material.

## Cosas útiles
Hechos:
- Simulador de física gratuito y de código abierto (repositorio público de Google DeepMind).
- Modelos XML de ejemplo listos para usar en `model/texture/` para texturas procedimentales y mapas de altura.
- API de Python para crear y compilar texturas procedimentales (`mujoco.MjSpec`, `add_texture`, campos como `builtin`, `frequency`, `seed`, `warp`, `clip`, `power`, `levels`, `softness`, `invert`, `params`).
- Ejemplos de código en pruebas de unidad que se pueden reutilizar para validar texturas y viscosidad.
- Documentación interactiva en `live.mujoco.org` para abrir los modelos XML en el navegador.
- Soporte para recarga en caliente de plugins de Studio con aislamiento de errores.
- MuJoCo Warp para simulación acelerada en GPU de objetos blandos (flexes).

Suposiciones (sin confirmar):
- Que los modelos de ejemplo funcionan sin modificaciones en cualquier sistema (depende de tener MuJoCo instalado).

## Avisos
Hechos:
- La viscosidad SPH solo aplica a flexes de 0D (partículas), no rígidos, y requiere `flex_viscosity > 0`.
- El IPC per-flex solo está soportado para flexes 2D no interpolados, sin adhesión de flex ni fricción capstan.
- Algunas funciones de MJWarp no soportan IPC en flexes 1D/3D o interpolados 2D.
- Los buffers de simulación (`make_data` / `put_data`) pueden desbordarse si no se dimensionan explícitamente (ej. `nconmax`, `njmax`, `njmax_nnz`).
- En MJWarp, un solo mundo (`nworld=1`) suele ser más lento en GPU que en CPU rápida debido a latencia de lanzamiento de kernels.
- Las texturas procedimentales tienen límites: `frequency` en [0, 1e6] con al menos uno positivo; `warp` en [0, 1e6] y restringido por frecuencia; `clip` debe cumplir 0 <= lo < hi <= 1; `power` finito y positivo; `levels` 0 o >= 2; `softness` en [0, 1]; `params` varía según builtin.
- No se menciona la licencia en el material revisado; verificar antes de usar en proyectos.
- MJWarp requiere GPU NVIDIA y CUDA para aceleración; no hay costos mencionados para usar el software.
- Cambios en estructuras de datos internas (`mjData`, `mjModel`, `mjsTexture`) y en la API de Studio (`ReloadStatusEvent` agregó campo `handler`) pueden romper compatibilidad con código existente.

Suposiciones (sin confirmar):
- Ninguna.

## ¿Sirve para sus proyectos?
Sí.
Por qué:
- Es un simulador de física gratuito y de código abierto, adecuado para proyectos personales con IA gratis.
- Permite conectores a APIs y modelos propios mediante Python y XML.
- Los modelos de textura y partículas son reutilizables en apps web y automatizaciones.
- MuJoCo Warp permite ejecutar simulaciones en lotes (batched rollouts) en GPU, útil para entrenamiento de IA.
- Requiere instalar MuJoCo y, para GPU, una NVIDIA compatible; no es una solución "lista para usar" en la web sin backend.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
