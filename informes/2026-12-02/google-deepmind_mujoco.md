# google-deepmind/mujoco

_Se revisaron los cambios: 11 commits, 64 archivos._

EN UNA LÍNEA: MuJoCo agregó soporte para ver muchas simulaciones a la vez en su visor Studio, cámaras personalizadas en USD y mejoras en su optimizador de ajuste de parámetros.

UTILIDAD: media

## Qué es
MuJoCo es un simulador de física de propósito general para dinámica de múltiples cuerpos con contacto, desarrollado por Google DeepMind. [Hecho]
El repositorio tiene 18 666 estrellas en GitHub. [Hecho]
Los archivos nuevos revisados usan la licencia Apache 2.0. [Hecho]

## Qué cambió
- Se pueden ver e interactuar con lotes de simulaciones (varias copias del mismo modelo) desde el visor Python de Studio. [Hecho]
- Se agregó un ejemplo de plugin en Python (`batch_sims.py`) que ejecuta un lote con colores, masas, inercias, poses iniciales y ruido de control aleatorios. [Hecho]
- Se agregaron las clases `Batch`, `BatchSource` y `MjBatchSource` para manejar el estado de simulaciones en lote en el visor. [Hecho]
- Se agregó `MjcCameraAPI` al esquema USD `mjcPhysics` para definir resolución, tipo de imagen, modo de seguimiento, distancia interpupilar, proyección y distorsión de cámaras en USD. [Hecho]
- Se documentó el diseño de los datos de restricciones de igualdad (`eq_data`) en la referencia de la API. [Hecho]
- Se actualizaron luces y colores en `option_offset.xml` para los nuevos valores predeterminados de Filament. [Hecho]
- Se corrigió el dibujo de la caja de perturbación de rotación usando aristas de cápsula. [Hecho]
- Se mejoró el optimizador SciPy en `sysid` para permitir opciones del usuario y rechazar Jacobian en el modo paralelo. [Hecho]
- Se ajustó la ruta de instalación (RPATH) de `mujoco_filament` y se evitó duplicar assets de Filament en paquetes de macOS. [Hecho]

Suposiciones:
- Que estos cambios están listos para usar en producción sin errores: sin confirmar.
- Que `batch_sims.py` funciona con cualquier modelo XML más allá del ejemplo de humanoid mostrado: sin confirmar.
- Que los cambios de Filament mejoran el rendimiento o el despliegue en macOS: sin confirmar.

## Cosas útiles
- MuJoCo es gratuito y de código abierto (licencia Apache 2.0 en los archivos nuevos). [Hecho]
- Ejemplo de código reutilizable: `python/mujoco/sample/studio/batch_sims.py` para ejecutar simulaciones en lote con aleatorización de dominio. [Hecho]
- Clase `Batch` en `python/mujoco/studio/batch.py` para gestionar múltiples simulaciones en el visor. [Hecho]
- Protocolo `BatchSource` y adaptador `MjBatchSource` en `python/mujoco/studio/batch_source.py`. [Hecho]
- API USD `MjcCameraAPI` para cámaras personalizadas en archivos USD. [Hecho]
- Pruebas de optimizador en `python/mujoco/sysid/tests/test_optimize.py`. [Hecho]

## Avisos
- Requiere instalar MuJoCo y, para algunas funciones, compilar código C++ o usar CUDA/Filament según el renderizador. [Hecho]
- La documentación de algunos cambios está en archivos `.rst` y `.md` dentro del repositorio; no hay garantía de estabilidad pública para las APIs nuevas de Studio: sin confirmar.
- El uso comercial está permitido bajo Apache 2.0, pero hay que incluir la licencia y avisos de copyright. [Hecho]
- Algunos cambios de `sysid` afectan el comportamiento del optimizador; revisar si se usa ajuste automático de parámetros. [Hecho]

## ¿Sirve para sus proyectos?
Sí. Es útil para proyectos personales con IA gratis porque permite simular entornos físicos y generar datos para entrenar modelos propios, y se puede conectar a APIs mediante Python. También sirve para automatizaciones que necesiten física simulada. Para apps web puras, su utilidad es menor porque es principalmente un simulador de escritorio/nativo, aunque el código menciona un visor web: sin confirmar qué tan funcional es para apps web. [Hecho + inferencia lógica]

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
