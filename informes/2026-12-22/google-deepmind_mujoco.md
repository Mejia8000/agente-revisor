# google-deepmind/mujoco

_Se revisaron los cambios: 6 commits, 26 archivos._

EN UNA LÍNEA: MuJoCo es un simulador de física de Google DeepMind que ahora soporta contacto IPC en objetos flexibles 2D y 3D en GPU.
UTILIDAD: baja

## Qué es
- Repositorio público `google-deepmind/mujoco` con 19,145 estrellas.
- Simulador de física de propósito general para dinámica de múltiples cuerpos con contacto.
- Incluye motor en C, bindings para Python, soporte para GPU mediante MuJoCo Warp (MJWarp) e integración con Unity.

## Qué cambió
- Unity: soporta la bandera pasiva legacy como fallback y el integrador discreto.
- Documentación: se añadió imagen de vista previa predeterminada y video en línea en la página de resumen.
- MJWarp: soporta flexiones trilineares volumétricas (`dof="trilinear"`) con contacto IPC en flexiones 2D y 3D.
- Texturas KTX: `embed="true"` está en desuso; ahora inserta los bytes crudos y muestra una advertencia de compilación. En una versión futura será un error.
- MJWarp: se dividió la fase estrecha especulativa para reducir los tiempos de compilación JIT.
- Modelo de ejemplo `model/flex/pinch.xml` actualizado para comparar lado a lado el contacto estándar (`efc`) contra IPC.
- Métricas de rendimiento en GPU H100: con 64 mundos en paralelo, algunas escenas son entre 1.8x y 68.1x más rápidas que un núcleo de CPU; con un solo mundo, la GPU suele ser más lenta que un núcleo rápido de CPU.
- Se añadieron metadatos para compartir en redes sociales (Open Graph y Twitter) en la plantilla de documentación.

## Cosas útiles
- Modelos de ejemplo en `model/flex/` (por ejemplo, `pinch.xml`, `bag.xml`, `bag_hoop.xml`).
- Documentación de rendimiento en `doc/skills/deformables/` con tablas de tiempos y comparaciones en GPU.
- Script de pruebas `doc/skills/deformables/scripts/benchmark_mjwarp.py`.
- Bindings de Python y C para reutilizar en proyectos propios.
- Ejemplo de comparación `efc` vs IPC en `model/flex/pinch.xml`.

## Avisos
- MJWarp está diseñado para GPU; el material menciona pruebas en GPU H100, pero no indica explícitamente el hardware mínimo requerido (sin confirmar).
- Con un solo mundo o lotes pequeños (`nworld=1`), MJWarp en GPU puede ser más lento que un núcleo de CPU rápido.
- Algunos buffers (`make_data`/`put_data`) pueden desbordarse; se recomienda ajustar `nconmax`, `njmax` y `njmax_nnz` manualmente.
- IPC no soporta: flexiones 1D, shell cages con `elastic2d != "none"` y `dof="trilinear"`, flexiones `quadratic`, adhesión IPC (salvo cohesión de contacto en `dim="0"`), fricción capstan con IPC, colisión flex contra SDF o HField, `sleep` con integrador discreto o `<edge equality="true"/>`, y sensores de contacto `linvel`/`angvel`.
- `embed="true"` en texturas KTX será un error en versiones futuras; usar `embed="raw"` o `embed="auto"`.
- No se menciona licencia ni costo en el material revisado (sin confirmar).

## ¿Sirve para sus proyectos?
No. Los proyectos descritos (IA gratis con conectores a APIs, modelos propios, apps web y automatizaciones) no parecen requerir un simulador de física de propósito general. MuJoCo está orientado a robótica y simulación de cuerpos rígidos y deformables, y no es un conector de APIs ni una herramienta para desarrollo web o automatización de tareas. Solo sería útil si uno de esos proyectos necesita simular física y puede ejecutarse en Python o C con GPU.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
