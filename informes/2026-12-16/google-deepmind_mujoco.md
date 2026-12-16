# google-deepmind/mujoco

_Se revisaron los cambios: 18 commits, 185 archivos._

EN UNA LÍNEA: MuJoCo es un simulador de física de Google DeepMind que pasó a la versión 4.2.1 con mejoras en contacto de objetos flexibles, campos de altura y velocidad.
UTILIDAD: baja

## Qué es
- MuJoCo es un simulador de física de propósito general para dinámica de múltiples articulaciones con contacto.
- Lo desarrolla Google DeepMind.
- El repositorio público en GitHub tiene 19 038 estrellas.
- La versión de la biblioteca cambió de 4.2.0 a 4.2.1.

## Qué cambió
- Se agregó contacto IPC por objeto flexible (`<contact ipc="false|true"/>`) y se dejó en desuso el marcador global `<flag ipc="enable"/>`.
- Se agregó proyección de cara exterior y eliminación de duplicados en costuras para campos de altura.
- Se agregó un colidador analítico exacto para triángulo contra triángulo en colisiones 2D de objetos flexibles y autocolisiones.
- Se suprimen pares adhesivos IPC ocultos con una prueba de rayos de línea de visión.
- Se importó el código de google-deepmind/mujoco_warp al repositorio.
- Los campos de altura ahora aceptan una textura integrada 2D como fuente de datos de elevación.
- Se agregaron funciones C-ABI: `mjs_addFlexDefault` y `mjs_makeFlexDefault`.
- Se corrigieron errores de compilación, variables sin usar y se mejoró el rendimiento en simulaciones deformables y generales.
- Las versiones precompiladas para macOS ya no soportan Intel x86_64 ni universal2; solo Apple Silicon (arm64).
- Se agregaron modelos de ejemplo: conectores a escala real, atado de nudos 1D, cinta adhesiva y fricción capstan en tendones.

## Cosas útiles
- Código del repositorio en GitHub.
- Ejemplos de modelos en carpetas como `model/flex/` y `model/tendon/`.
- Funciones de API C para crear objetos flexibles con clase predeterminada.
- Documentación actualizada de API y XML.
- MuJoCo Warp incluido en el repositorio.

## Avisos
- Requisitos: se necesita compilar desde código fuente o descargar versiones precompiladas; en macOS solo funciona en Apple Silicon (arm64) en las versiones precompiladas.
- Licencia: algunos archivos muestran licencia Apache 2.0, pero no se confirma la licencia de todo el repositorio (sin confirmar).
- Costo: el material no menciona costo (sin confirmar si es gratis para uso comercial).
- Límites: el contacto IPC requiere integrador discreto, solucionador Newton o CG, y no se combina con `fwdinv` ni `sleep`; no todos los tipos de objetos flexibles lo soportan.
- Riesgos: hay cambios que rompen compatibilidad con versiones anteriores en objetos flexibles, campos de altura y solucionadores; modelos existentes pueden comportarse diferente.
- Algunas funciones están en desuso y se eliminarán en versiones futuras.

## ¿Sirve para sus proyectos?
No. MuJoCo es un simulador de física para robótica y mecánica, no una herramienta de IA generativa ni de conectores a APIs de IA. El material no menciona soporte para apps web ni automatizaciones. Solo sería útil si sus proyectos personales incluyen simulación física de robots o mecanismos, lo cual no se indica en su descripción.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
