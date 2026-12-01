# NVIDIA/Megatron-LM

_Se revisaron los cambios: 13 commits, 89 archivos._

EN UNA LÍNEA: Megatron-LM de NVIDIA es una biblioteca para entrenar modelos transformer muy grandes en múltiples GPUs, con mejoras recientes en pruebas y eficiencia de inferencia.
UTILIDAD: baja

## Qué es
Hechos:
- Es un repositorio de NVIDIA con 18 599 estrellas.
- Su descripción oficial dice que es investigación continua para entrenar modelos transformer a gran escala.
- Incluye código para entrenamiento distribuido, optimizadores, inferencia y pruebas automáticas.
- Los cambios recientes tocan principalmente pruebas (tests), configuración de integración continua (CI) y soporte para context parallelism en FlashAttention 4.

Suposiciones:
- No se confirma si incluye modelos ya entrenados listos para descargar y usar.

## Qué cambió
Hechos:
- Se actualizó Emerging-Optimizers de la versión 0.3.0 a la 0.5.0.
- Se agregó soporte para "batch-invariant all-gather context parallelism", que requiere Transformer-Engine >= 2.20.0, FlashAttention 4 y softmax_type vanilla.
- Se agregaron pruebas para que el forward con context parallelism sea idéntico bit a bit al de CP=1.
- Se movieron varias pruebas de inferencia a carpetas aisladas (isolated/two_rank) y se agregó la marca pytest.mark.single_rank a muchas pruebas.
- Se eliminaron scripts de CI antiguos (run_batch_invariant_fp8.sh, run_disagg_pairwise.sh).
- Se agregó una función para liberar caché de CUDA (torch.cuda.empty_cache) al reanudar modelos de inferencia en RL.
- Se actualizó la documentación de envío de cambios (submit.md) con el texto de licencia de NVIDIA.

Suposiciones:
- Sin confirmar que estos cambios estén disponibles en una versión estable publicada; solo se ven en el repositorio.

## Cosas útiles
Hechos:
- Código de ejemplo para optimizadores emergentes (Muon, SOAP, Lion) en megatron/core/optimizer.
- Ejemplos de pruebas unitarias reutilizables en tests/unit_tests.
- Herramientas de CI en .github/workflows y tests/unit_tests/run_ci_test.sh.
- No se mencionan modelos ni APIs gratuitas listas para usar.

Suposiciones:
- Sin confirmar que el código de ejemplos se pueda copiar y usar fuera de este repositorio sin dependencias pesadas.

## Avisos
Hechos:
- Requiere GPUs de NVIDIA (H100, GB200 mencionadas en las pruebas), CUDA, Transformer Engine y FlashAttention 4 para algunas funciones.
- Algunas funciones nuevas solo funcionan con context_parallel_size > 1 y cp_comm_type="all_gather".
- La documentación submit.md incluye un aviso legal de NVIDIA que restringe el uso sin un acuerdo de licencia expreso (sin confirmar si aplica a todo el repositorio o solo a ese documento).
- Es investigación en curso ("Ongoing research"), por lo que las APIs pueden cambiar.
- No hay mención de costos, pero el hardware requerido es caro.

Suposiciones:
- Sin confirmar que sea gratuito para uso personal.

## ¿Sirve para sus proyectos?
No.
Por qué: Sus proyectos son personales con IA gratis, conectores a APIs, modelos propios, apps web y automatizaciones. Megatron-LM está diseñado para entrenamiento a gran escala de transformers en clústeres de GPUs NVIDIA costosas, no para conectores a APIs ligeras ni apps web sencillas. Además, requiere hardware especializado y conocimientos de entrenamiento distribuido.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
