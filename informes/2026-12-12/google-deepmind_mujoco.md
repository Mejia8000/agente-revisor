# google-deepmind/mujoco

_Se revisaron los cambios: 33 commits, 125 archivos._

EN UNA LÍNEA: MuJoCo es un simulador de física de código abierto de DeepMind con mejoras recientes en detección de colisiones, compilación y herramientas de estudio.
UTILIDAD: media

## Qué es
- MuJoCo es un simulador de física de propósito general para dinámica multicorpo con contacto. (hecho)
- El repositorio es google-deepmind/mujoco y tiene 18,919 estrellas. (hecho)
- Incluye código en C, C++ y Python, con enlaces para Python (mujoco, mujoco_warp). (hecho)
- Los archivos llevan encabezados con licencia Apache 2.0. (hecho)

## Qué cambió
- Se corrigieron errores de precisión numérica en NativeCCD (detección de colisiones convexas). (hecho)
- Se corrigieron errores en la fase estrecha de colisiones SDF en MuJoCo y MuJoCo Warp. (hecho)
- Se movieron mj_stepSkip y eulerDampDependsOnVel a engine_step.{h,c}. (hecho)
- Se renombró el helper interno BaseName a mju_baseName. (hecho)
- Se agregó engine_lengthrange.{h,c} para calcular rangos de longitud de actuadores. (hecho)
- Se extrajeron helpers de actuadores a xml_shortcut.{h,cc}. (hecho)
- Se extrajo user_init.h de user_api.h. (hecho)
- Se mejoró la compilación con Bazel y CMake (caché de dependencias, verificaciones de archivos BUILD, construcciones independientes de sample y simulate). (hecho)
- Studio ahora avisa a los complementos sobre recargas con ReloadStatusEvent y permite detener el bucle desde otro hilo con ViewerHandle.request_stop. (hecho)
- Se documentó el solucionador de islas de MJWarp y se actualizaron benchmarks a 52 modelos. (hecho)
- Se agregó documentación de adhesión AL-IPC para modelos deformables (flexibles). (hecho)
- Las versiones precompiladas para macOS ahora solo soportan Apple Silicon (arm64); se eliminó Intel x86_64 y universal2. (hecho)

## Cosas útiles
- Código abierto y gratis bajo licencia Apache 2.0. (hecho)
- Enlaces para Python y ejemplos de código en sample/ y simulate/. (hecho)
- MuJoCo Studio para visualizar y depurar simulaciones. (hecho)
- Soporte para WebAssembly (WASM) según los flujos de integración continua. (hecho)
- Modelos de referencia en model/flex/ y model/plastic/. (hecho)
- Scripts de benchmark y pruebas en test/ y doc/skills/deformables/scripts/. (hecho)

## Avisos
- Se necesita saber programar en C/C++ o Python para usar la API. (sin confirmar: no está escrito explícitamente en el material)
- Algunas funciones nuevas están en C y requieren compilar el proyecto. (hecho)
- Las versiones precompiladas para macOS ya no soportan Intel x86_64. (hecho)
- Cambios internos (renombrados y movimientos de funciones) pueden romper código que use nombres o rutas antiguas. (sin confirmar: es una inferencia basada en los cambios mostrados)
- Algunas características de MJWarp tienen límites (por ejemplo, no soporta dof="quadratic" ni adhesión IPC en GPU en ciertos casos). (hecho, según la documentación incluida)
- No se mencionan costos de uso del código. (hecho)

## ¿Sirve para sus proyectos?
Sí, con reservas. Puede ser útil para proyectos personales que necesiten simulación de física (por ejemplo, robótica o automatización física), y tiene enlaces para Python y soporte para WebAssembly. No es una herramienta de IA directa ni está enfocada en apps web tradicionales, por eso la utilidad es media. (sin confirmar: la idoneidad depende del caso de uso específico, que no se conoce en detalle)

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
