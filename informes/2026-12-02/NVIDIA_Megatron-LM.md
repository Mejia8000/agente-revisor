# NVIDIA/Megatron-LM

_Se revisaron los cambios: 12 commits, 55 archivos._

EN UNA LÍNEA: NVIDIA actualizó Megatron-LM a la versión 0.22.0 con mejoras en entrenamiento distribuido de modelos grandes, soporte para cuDNN en atención y cambios en la gestión de memoria y gradientes.
UTILIDAD: baja

## Qué es
- Megatron-LM es un repositorio de investigación de NVIDIA para entrenar modelos transformer a gran escala (descripción del repositorio).
- Tiene 18.607 estrellas en GitHub.
- La versión actual es 0.22.0 (archivo megatron/core/package_info.py).
- El código nuevo lleva licencia Apache-2.0 (archivo megatron/core/ssm/context_parallel/gdp_cudnn.py).

## Qué cambió
Hechos (lo que muestra el material):
- Se actualizó la versión de 0.21.0 a 0.22.0.
- Se añadió un script de control de pull requests borradores y su prueba (.github/scripts/pr_draft_gate.sh y test_pr_draft_gate.sh).
- Se cambió la documentación de paralelismo tensor generalizado (GTP) sobre cadenas de prefetch y finalización de reduce-scatter.
- En el ejemplo de entrenamiento GPT-3 175B se eliminó el tamaño de lote global fijo y se añadió un tamaño de lote global para evaluación.
- Se añadió la opción --no-bind-to-gpu-numa-node; por defecto ahora cada proceso se vincula a los CPUs del nodo NUMA de su GPU.
- Se cambió el backend de GDP (Gated Delta Product) de CuTeDSL a cuDNN Frontend: se añadió megatron/core/ssm/context_parallel/gdp_cudnn.py y se eliminó megatron/core/ssm/context_parallel/gdp_cutedsl.py.
- Se añadió la función fused_mla_rope_kv_split_emb_grad para calcular solo el gradiente de k_pos_emb sin calcular gradientes de clave y valor.
- Se modificó el programador de tasas de aprendizaje para usar tamaños de lote programados por iteración (step batch sizes).
- Se modificó la captura de logits en distilación para clonar los logits y evitar que se sobrescriban entre pérdidas.
- La documentación advierte que lecturas de búfer obsoletos o reduce-scatter perdidos no lanzan error y pueden entrenar con gradientes incorrectos (docs/api-guide/core/generalized_tensor_parallel.md).

Suposiciones (sin confirmar):
- Que los cambios mejoran el rendimiento en entrenamiento real (el material no mide rendimiento).
- Que cuDNN Frontend estará disponible en todos los entornos donde se use el código.

## Cosas útiles
- Script de ejemplo: examples/gpt3/train_gpt3_175b_distributed.sh (entrenamiento distribuido de GPT-3 175B).
- Pruebas reutilizables: tests/unit_tests/generalized_tensor_parallel/test_gtp_plan.py (plan de prefetch de GTP) y tests/unit_tests/training/distillation/test_student_logits_capture.py (captura de logits).
- Nueva función de código: fused_mla_rope_kv_split_emb_grad en megatron/core/fusions/fused_mla_yarn_rope_apply.py.
- Nuevo backend de GDP para cuDNN: megatron/core/ssm/context_parallel/gdp_cudnn.py.
- Todo el código está bajo licencia Apache-2.0 (uso gratuito, pero es código de investigación de NVIDIA).

## Avisos
- Requiere GPUs NVIDIA y entorno de entrenamiento distribuido; no es para ejecutar en una computadora personal común.
- Algunas funciones nuevas requieren cuDNN Frontend (nvidia-cudnn-frontend) y Transformer Engine; si no están instaladas, el código lanza error.
- Algunas pruebas requieren GPUs de arquitectura Blackwell (SM100).
- Riesgo: cambios en la gestión de gradientes y prefetch pueden causar errores silenciosos (gradientes incorrectos sin aviso) si se usan fuera de las condiciones probadas.
- No hay costos de licencia, pero el uso requiere infraestructura de GPU costosa.

## ¿Sirve para sus proyectos?
No. Sus proyectos son personales con IA gratis (conectores a APIs, modelos propios), apps web y automatizaciones. Megatron-LM es un framework de entrenamiento a gran escala que necesita muchos GPUs y conocimientos de infraestructura distribuida; no está diseñado para conectores simples a APIs ni apps web ligeras.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
