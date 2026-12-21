# NVIDIA/Megatron-LM

_Se revisaron los cambios: 7 commits, 43 archivos._

EN UNA LÍNEA: Megatron-LM actualiza sus pruebas de integración continua, añade un kernel de Triton para acelerar el conteo de tokens en MTP y corrige detalles en el reparto de modelos MoE y Nemotron Omni.

UTILIDAD: Baja

## Qué es
Megatron-LM es una biblioteca técnica de NVIDIA en Python y PyTorch diseñada para entrenar modelos gigantescos de inteligencia artificial (LLMs y modelos multimodales) repartiendo el cálculo y la memoria entre múltiples tarjetas gráficas (GPUs) de alto rendimiento.

## Qué cambió
- **Nuevo kernel en Triton para MTP (*Multi-Token Prediction*):** Se agregó `fused_mtp_acceptance_counts.py`, que sustituye varias operaciones lentas de PyTorch por una sola función en GPU para calcular cuántas predicciones de tokens coincidieron con las etiquetas reales.
- **Corrección de errores en excepciones (`dist_checkpointing`):** En la función de ayuda `debug_time`, se eliminó un comando `return` dentro de un bloque `finally`, el cual provocaba que se ocultaran y silenciaran errores si el código tardaba menos de cierto tiempo.
- **Mejoras para Nemotron Omni y Hugging Face:** Se actualizó la compatibilidad con la biblioteca `transformers` (ahora admite versiones inferiores a 5.26) y se permite cargar y exportar metadatos del modelo multimodal Nemotron Omni de forma nativa sin forzar la ejecución de código remoto no verificado (`trust_remote_code=False`).
- **Ajustes en modelos de mezcla de expertos (MoE):** Se corrigió la asignación de sesgos (*biases*) replicados al reorganizar pesos entre diferentes grupos de GPUs (*cross-EP weight refit*).
- **Refactorización en paralelismo tensorial generalizado (GTP):** Se separaron las operaciones de recolección y reducción de tensores en un módulo nuevo (`gtp_placements.py`).
- **Cambios en pruebas automatizadas (CI):** Se actualizó `pytest-testmon` a la versión 2.4.2 y se configuró el sistema para que ejecute únicamente las pruebas del componente *Bridge* cuando solo se toquen esos archivos.

## Cosas útiles
- **Ejemplo de kernel de Triton:** El archivo `megatron/core/fusions/fused_mtp_acceptance_counts.py` sirve como código de referencia para aprender a comparar tensores de enteros bidimensionales en GPU directamente con Triton y evitar conversiones intermedias en PyTorch.
- *Nota sobre modelos o APIs gratis:* Este repositorio no ofrece APIs públicas gratuitas ni modelos listos para usar en un clic; es código fuente para entrenamiento avanzado.

## Avisos
- **Requisitos de hardware extremos:** Está diseñado para servidores y clústeres con tarjetas gráficas profesionales de NVIDIA (como H100 o GB200); no está pensado para ordenadores portátiles o servidores básicos.
- **Dependencias pesadas:** Requiere configurar entornos complejos con CUDA, PyTorch, Triton y herramientas propietarias como Transformer Engine.
- **Licencia:** Distribuido habitualmente bajo licencias de código abierto de NVIDIA (sin confirmar el texto de cada submódulo en esta entrega), pero su uso en infraestructura propia implica altos costos de electricidad o alquiler de GPUs en la nube.

## ¿Sirve para sus proyectos?
**No.** 
Megatron-LM es una herramienta para entrenar o ajustar modelos gigantes en supercomputadoras o centros de datos. Para proyectos personales con IA gratuita (consumir APIs de OpenAI/Anthropic/Google, conectar modelos ligeros locales), crear aplicaciones web o montar automatizaciones, esta herramienta es excesivamente compleja, innecesaria y no funcionará en hardware doméstico o servidores estándar.
