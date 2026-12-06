# NVIDIA/Megatron-LM

_Se revisaron los cambios: 6 commits, 219 archivos._

EN UNA LÍNEA: Actualización profunda del motor de inferencia y entrenamiento distribuido de NVIDIA, sumando soporte para modelos gigantes K-EXAONE MoE y refinando el muestreo de texto.
UTILIDAD: Baja

## Qué es
Megatron-LM es un sistema avanzado desarrollado por NVIDIA para entrenar y ejecutar modelos de lenguaje masivos (como GPT o modelos de expertos MoE) repartidos entre docenas o cientos de tarjetas gráficas (GPUs) profesionales en centros de datos.

## Qué cambió
* **Soporte para modelos K-EXAONE MoE**: Se agregó compatibilidad para convertir e importar pesos de los modelos de LG AI Research (K-EXAONE de 236B y 750B) entre el formato de Hugging Face y Megatron.
* **Muestreo de texto mejorado**: Ahora se permite usar juntos los filtros de probabilidad `top-k` y `top-p` (antes generaba error en algunos casos). También se introdujo formalmente la bandera `is_greedy` para forzar que el modelo siempre elija la palabra más probable cuando la temperatura sea cero o `top_k=1`.
* **Mejoras en el servidor web de inferencia**: Se corrigió el cálculo de tokens usados en respuestas con opciones múltiples (`n > 1`) y la cancelación de peticiones incompletas en transmisiones en vivo (streaming).
* **Compatibilidad con FlashAttention-4 y MLA**: Se agregaron alertas y restricciones para GPUs Hopper/Blackwell cuando se ejecutan esquemas de atención complejos (como la atención multi-latente estilo DeepSeek) o versiones recientes de FlashAttention.
* **Optimización en comunicaciones distribuidas**: Ajustes internos en la memoria compartida (PDL en kernels Triton y optimización de buffers en FSDP v2) para GPUs modernas.

## Cosas útiles
* **Ejemplos de lógica de muestreo**: El archivo `torch_sampling.py` sirve como referencia de código reutilizable para entender cómo aplicar matemáticamente `top-k` y luego `top-p` en PyTorch.
* **Detokenizador en tiempo real**: El módulo `incremental_detokenizer.py` contiene lógica útil para procesar tokens de texto a caracteres mientras se transmiten vía streaming, evitando caracteres incompletos o símbolos rotos.

## Avisos
* **Requisitos muy elevados**: Requiere hardware profesional NVIDIA (GPUs como A100, H100 o Blackwell) y entornos Linux configurados con dependencias complejas (CUDA, Triton, Transformer Engine).
* **Licencia**: Código bajo licencia Apache-2.0 (código abierto permisivo).
* **Complejidad y costos**: No está diseñado para correr en computadoras comunes ni en entornos gratuitos sencillos (como Google Colab gratuito), ya que consume enormes cantidades de memoria gráfica y requiere múltiples GPUs para la mayoría de sus funciones.

## ¿Sirve para sus proyectos?
**No.** 
Para proyectos personales de bajo costo, automatizaciones o aplicaciones web sencillas, este proyecto es excesivamente complejo y pesado. Requiere infraestructura de servidores de alto rendimiento que no está disponible de forma gratuita. Para tus aplicaciones y conectores de API, te resultará mucho más práctico consumir APIs externas directas (como OpenAI, Groq o Google) o usar motores locales ligeros como Ollama o vLLM.
