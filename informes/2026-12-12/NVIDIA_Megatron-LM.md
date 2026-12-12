# NVIDIA/Megatron-LM

_Se revisaron los cambios: 4 commits, 53 archivos._

EN UNA LÍNEA: Mejoras en el solapamiento de comunicación y cómputo para modelos híbridos MoE y una receta de preentrenamiento para Inkling 2 en clústeres GB200.

UTILIDAD: baja

## Qué es
Megatron-LM es una herramienta desarrollada por NVIDIA diseñada para entrenar y ajustar modelos masivos de inteligencia artificial generativa a lo largo de clústeres con decenas o cientos de tarjetas gráficas (GPUs).

## Qué cambió
- **Agrupación de capas en modelos híbridos (`HybridStack`)**: Ahora se puede usar una sintaxis con corchetes (por ejemplo, `[M*E]`) dentro del patrón de capas híbridas para juntar varias capas consecutivas en un solo turno de planificación (planificador 1F1B), permitiendo solapar la comunicación entre expertos (MoE) con los cálculos de la GPU.
- **Correcciones en grupos de paralelismo de tensores (TP)**: Se corrigió la máscara de relleno (*padding mask*) y las proyecciones Q/KV en capas de atención cruzada para que utilicen explícitamente el grupo de proceso de tensores asignado al modelo y no dependan de grupos globales.
- **Receta de preentrenamiento para Inkling 2 Small**: Se agregó una plantilla de configuración para preentrenar el modelo `thinkingmachines/Inkling-2-Small` en entornos distribuidos de 128 GPUs NVIDIA GB200, adaptando su tokenizador para fijar adecuadamente los identificadores de inicio y fin de texto (`<|begin_of_text|>` y `<|endoftext|>`).
- **Compatibilidad de guardado**: Los puntos de control (*checkpoints*) guardados con patrones agrupados (con corchetes) pueden cargarse sin problemas en configuraciones sin corchetes y viceversa.

## Cosas útiles
- **Código del tokenizador personalizado**: En `megatron/bridge/models/inkling/inkling2/inkling2_tokenizer.py` se muestra cómo cargar un tokenizador de Hugging Face y reasignar los tokens de inicio (BOS) y fin de texto (EOS) sin alterar el tamaño del vocabulario original.
- **Configuración de preentrenamiento**: La receta `inkling2_small_pretrain_128gpu_gb200_bf16_config` sirve como referencia técnica para configurar arquitecturas híbridas con MoE y Mamba.

## Avisos
- **Requisitos de hardware extremos**: La nueva receta requiere 128 GPUs NVIDIA GB200 (sin confirmar si funcionará en configuraciones reducidas sin reescribir la configuración de paralelismo).
- **Limitaciones de las capas agrupadas**: La función de solapamiento MoE rechaza modelos que usen grafos CUDA (`cuda_graph_impl != 'none'`), capas personalizadas externas, conexiones MoE con atajos (*shortcut connections*) o recómputo completo de activaciones.
- **Licencia**: El repositorio opera bajo licencia Apache 2.0.

## ¿Sirve para sus proyectos?
No. Megatron-LM está enfocado en el entrenamiento distribuido de modelos fundacionales a escala de centros de datos o supercomputadoras. No está pensado para crear aplicaciones web, flujos de automatización ni para interactuar con APIs gratuitas o ejecutar modelos pequeños en equipos locales.
