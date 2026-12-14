# NVIDIA/Megatron-LM

_Se revisaron los cambios: 2 commits, 100 archivos._

EN UNA LÍNEA: Reorganización interna de cómo se reparten y transforman las secuencias largas entre varias tarjetas gráficas (paralelismo de contexto) y actualización de pruebas para hardware GB200.

UTILIDAD: baja

## Qué es
Megatron-LM es una biblioteca de NVIDIA desarrollada para entrenar y ajustar modelos de lenguaje gigantescos repartiendo el trabajo de cálculo y memoria entre decenas, cientos o miles de tarjetas gráficas (GPUs) conectadas en red.

## Qué cambió
- **Nuevo sistema para repartir secuencias largas (Context Parallelism / CP):** Se eliminó el gestor anterior que cambiaba los formatos a nivel global de capas (`ContextParallelLayoutManager`). Ahora cada bloque de atención o mezclador se encarga de convertir temporalmente los datos a su formato interno (`zigzag` o `contiguous`) y restaurarlos a la disposición global antes de sumarlos a la ruta principal (residual).
- **Configuración estricta antes de ejecutar:** Los formatos de reparto ahora se resuelven de forma obligatoria al definir la configuración del modelo (`TransformerConfig`) bajo los campos `global_cp_layout`, `linear_attention_cp_layout` y `attention_cp_layout`. Se rechazan configuraciones contradictorias o el uso del valor automático dinámico (`cp_partition_mode="auto"`).
- **Ajustes en modelos y capas específicas:** Se adaptaron arquitecturas híbridas y capas como Mamba, Gated Delta Net (GDN) y modelos LLaVA para validar que usen la disposición de contexto que sus núcleos de cálculo soportan.
- **Sincronización de pruebas:** Se actualizaron los números de referencia esperados (*golden values*) en pruebas automáticas para sistemas DGX con arquitectura GB200.

## Cosas útiles
- **Ejemplos de código:** No incluye herramientas gratuitas de uso directo, APIs listas para consumir ni modelos pequeños ejecutables en computadoras convencionales.
- Para desarrolladores de infraestructura distribuida avanzada, el archivo `megatron/core/context_parallel/module.py` muestra cómo intercambiar fragmentos de secuencias entre GPUs sin romper el historial de cálculo de PyTorch.

## Avisos
- **Requisitos extremos:** Requiere entornos de computación de alto rendimiento con múltiples GPUs profesionales de NVIDIA (como A100, H100 o GB200) y bibliotecas especializadas como CUDA, NCCL y Transformer Engine.
- **Límites técnicos:** La conversión de formatos de paralelismo de contexto está restringida únicamente a entrenamiento (no aplica en inferencia), no admite atención cruzada (*cross-attention*) y tiene incompatibilidades explícitas con *CUDA Graphs* en secuencias empaquetadas.
- **Riesgo de ruptura:** Si ya tenías scripts con nombres de variables antiguos (como `residual_state_layout`), ahora fallarán porque fueron renombrados a `global_cp_layout`.

## ¿Sirve para sus proyectos?
**No.** Megatron-LM no está diseñado para aplicaciones web, bots, conectores a servicios externos ni proyectos personales con modelos ligeros o gratuitos. Es un entorno de infraestructura masiva orientado exclusivamente al entrenamiento distribuido en supercomputadoras o centros de datos. Para tus desarrollos web y automatizaciones, es mucho más adecuado consumir modelos mediante APIs públicas o utilizar librerías ligeras de ejecución local como llama.cpp u Ollama.
