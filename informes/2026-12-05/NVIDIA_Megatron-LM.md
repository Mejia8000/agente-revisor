# NVIDIA/Megatron-LM

_Se revisaron los cambios: 13 commits, 155 archivos._

EN UNA LÍNEA: Actualización masiva de Megatron-LM que añade soporte de conversión y entrenamiento para nuevos modelos (DeepSeek-V4, Qwen4-Exp, EXAONE 4.5, MiniMax-M3) y optimizaciones en MoE con Transformer Engine.

UTILIDAD: Baja

## Qué es
NVIDIA Megatron-LM es una biblioteca de investigación y código abierto diseñada para entrenar modelos de lenguaje gigantes (LLMs) distribuyendo el trabajo a través de miles de GPUs en centros de datos.

## Qué cambió
- **Nuevos puentes de conversión de modelos (Bridges):** Se integró la capacidad de convertir y entrenar arquitecturas recientes o experimentales desde Hugging Face hacia Megatron:
  - **DeepSeek-V4:** Soporte para capas híbridas de atención comprimida (CSA/HCA), MoE con enrutamiento hash y cuantización mixta FP8/MXFP4.
  - **Qwen4-Exp (Qwen3.8-Flash-Next):** Soporte para capas Gated DeltaNet, conexiones residuales con compuertas (Gated Residuals) y atención dispersa QSA.
  - **EXAONE 4.5:** Modelo multimodal de visión y lenguaje (VLM) con decodificador Post-LN y mecanismo de atención por ventanas.
  - **MiniMax-M3:** Modelo multimodal con codificador de visión tipo CLIP y arquitectura de texto MoE dispersa.
  - **Nemotron Omni:** Soporte para variantes multimodales con audio mediante el codificador Parakeet.
- **Integración de MegaMOE con Transformer Engine:** Se añadió el motor `--moe-megakernel-backend te` para ejecutar operaciones de expertos (MoE) fusionadas con comunicación NCCL EP.
- **Balanceo de cuantiles en espacio logit:** Nueva opción `--moe-router-qb-bias-space logit` para evitar el desbalanceo en el enrutamiento de expertos MoE sin deformar los histogramas en funciones sigmoidales.
- **Plantillas y recetas compartidas:** Se añadieron configuraciones estándar de preentrenamiento y utilidades de optimizadores (incluyendo el optimizador Muon y Adam fusionado con decaimiento de coseno).
- **Mejoras en inferencia MTP (Multi-Token Prediction):** Paso de confirmación de tokens con formas fijas y sin sincronización de host bajo grafos de CUDA.

## Cosas útiles
- **Código reutilizable de optimizadores:** En `megatron/bridge/recipes/utils/optimizer_utils.py` hay implementaciones de configuración listas para usar con algoritmos avanzados como **Muon** (`distributed_muon_with_cosine_annealing`) y **Fused Adam** con cosine annealing.
- **Esquemas de conversión:** Los archivos en `megatron/bridge/models/` contienen la lógica matemática para mapear pesos y capas entre implementaciones de Hugging Face y modelos paralelos.

## Avisos
- **Requisitos de hardware extremos:** Megatron-LM requiere hardware NVIDIA empresarial (múltiples GPUs como A100, H100 o Blackwell) y entornos Linux con librerías complejas (CUDA, Transformer Engine, NCCL, Triton).
- **Licencia:** Código bajo licencia permisiva Apache-2.0.
- **Costos:** El software es gratuito, pero ejecutar o entrenar estos modelos requiere servidores de computación de alto rendimiento con costos elevados.
- **Modelos experimentales:** Arquitecturas como "DeepSeek-V4" o "Qwen4-Exp" hacen referencia a esquemas internos o experimentales en el código de investigación de NVIDIA (sin confirmar disponibilidad de pesos públicos en todas estas variantes).

## ¿Sirve para sus proyectos?
**No.** 
Megatron-LM no está diseñado para aplicaciones web, automatizaciones ni proyectos personales con APIs gratuitas. Es una herramienta de infraestructura pesada para entrenar modelos desde cero o realizar ajustes distribuidos en supercomputadoras o clústeres de GPUs. Para sus proyectos con APIs y apps web, herramientas como bibliotecas de inferencia local ligera (Ollama, vLLM) o clientes HTTP para APIs gratuitas son las opciones adecuadas.
