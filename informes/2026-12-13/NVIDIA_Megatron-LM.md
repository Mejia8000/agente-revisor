# NVIDIA/Megatron-LM

_Se revisaron los cambios: 5 commits, 40 archivos._

EN UNA LÍNEA:
Actualizaciones técnicas en Megatron-LM que añaden recetas de entrenamiento para modelos gigantes (Gemma 4 y K-EXAONE 2.0), inferencia MoE determinista y ajustes en sus contenedores Docker.

UTILIDAD:
Baja

## Qué es
Megatron-LM es una herramienta técnica desarrollada por NVIDIA para entrenar y ejecutar modelos de lenguaje de inteligencia artificial a gran escala, distribuyendo el cálculo entre decenas o cientos de tarjetas gráficas avanzadas.

## Qué cambió
- **Nuevas recetas de entrenamiento masivo:** Se añadieron recetas de preentrenamiento nativas para el modelo `K-EXAONE 2.0` (configurado para ejecutarse en 512 tarjetas gráficas NVIDIA H100) y para el modelo de lenguaje `Gemma 4 E4B` (diseñado para funcionar en 8 tarjetas H100 de 80 GB).
- **Inferencia determinista en MoE (Mezcla de Expertos):** Se rediseñó el proceso de reorganización de tokens (`unpermute`) mediante un mapa de ranuras (`slot map`). Esto evita sumar valores en órdenes aleatorios de hardware, haciendo que las salidas numéricas de la inferencia sean idénticas y repetibles bit a bit.
- **Modo solo texto en Gemma 4:** En el conector `Gemma4VLBridge`, se añadió la opción `text_only=True` para aislar y exportar únicamente la parte del modelo de lenguaje, ignorando los pesos de visión y audio.
- **Ajustes en contenedores e inferencia desagregada:** Se incorporó el grupo de dependencias `inference-disagg` (con librerías como `ai-dynamo` y `nixl`) y se eliminaron paquetes sobrantes de evaluación en las imágenes Docker.

## Cosas útiles
- **Ejemplo de filtrado de tensores:** La clase interna `_Gemma4TextStateSource` en `gemma4_vl_bridge.py` sirve como referencia de código para cargar únicamente pesos de lenguaje desde archivos `safetensors` de un modelo multimodal sin gastar memoria en visión.
- **Kernel Triton determinista:** En `megatron/core/inference/moe/permute.py` se incluye la función `_unpermute_tokens_kernel`, reutilizable para quienes desarrollen kernels en GPU con Triton que requieran reunir datos sin usar operaciones atómicas propensas a variaciones numéricas.

## Avisos
- **Requisitos de hardware inaccesibles:** Requiere tarjetas gráficas empresariales NVIDIA (arquitectura Hopper como H100). Las recetas añadidas exigen de 8 a 512 GPUs conectadas en paralelo.
- **Costos:** No es gratuito de ejecutar; el alquiler de un clúster de estas características en la nube cuesta miles de dólares (estimación sin confirmar según el proveedor de nube).
- **Límites de memoria:** En Gemma 4, si se intenta entrenar en menos de 8 GPUs H100, la memoria del optimizador desborda la VRAM de 80 GB a menos que se configure descarga por CPU.
- **Licencia:** El repositorio y los cambios están bajo licencia Apache 2.0.

## ¿Sirve para sus proyectos?
No. Sus proyectos están enfocados en automatizaciones, aplicaciones web e integraciones con APIs gratuitas o modelos personales pequeños. Megatron-LM es un framework de supercómputo para empresas o laboratorios de investigación que entrenan modelos fundacionales; no ofrece APIs listas para consumir ni funciona en entornos modestos o gratuitos.
