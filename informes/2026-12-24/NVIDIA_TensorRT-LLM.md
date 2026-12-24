# NVIDIA/TensorRT-LLM

_Se revisaron los cambios: 12 commits, 224 archivos._

EN UNA LÍNEA: TensorRT-LLM es una biblioteca de NVIDIA para ejecutar modelos de lenguaje grandes de forma eficiente en GPUs NVIDIA, con cambios recientes en kernels, eventos de host y atención visual.

UTILIDAD: baja

## Qué es
- TensorRT-LLM es un repositorio de NVIDIA con 15,354 estrellas que ofrece una API de Python para definir modelos de lenguaje grandes (LLMs) y ejecutar inferencia eficiente en GPUs NVIDIA. (hecho)
- Incluye componentes en Python y C++ para orquestar la ejecución de inferencia. (hecho)
- Está orientado a servir modelos en producción con GPUs NVIDIA, no a usar APIs gratuitas de terceros. (hecho, según la descripción del repositorio)

## Qué cambió
- Se agregó `tensorrt_llm/_torch/host_completion.py` y su documentación para controlar si los hilos de CPU esperan (sleep) o giran (spin) mientras la GPU termina su trabajo, mediante la variable de entorno `TLLM_HOST_COMPLETION_EVENTS` con valores `auto` (por defecto) o `0`. (hecho)
- La documentación de VisualGen/DeCo-Attention ahora requiere etiquetas de modalidad en cada llamada y describe un muestreo con 70% de peso a filas visuales y 30% al resto. (hecho)
- Se eliminó `tensorrt_llm/_torch/modeling_v2/models/minimax_m3/msa/kernels/msa_v1_decode.py` y la variable `TRTLLM_M3_MSA_V1_DECODE` ya no tiene efecto. (hecho)
- Los modelos multimodales de Nemotron Shortcut ahora tienen `supports_multimodal_breakable_cuda_graph = True`, y el enrutador rechaza gráficos CUDA breakables con varias etapas de canalización y codificador habilitado. (hecho)
- Se modificaron muchos kernels de GPU para arquitecturas Blackwell y Rubin (barreras de memoria de tensor, alineación FP8, GEMM directo, etc.). (hecho)
- Se agregaron archivos nuevos para capacidades del trabajador, huella dactilar del tokenizador, supresión de tokens Whisper y extracción de logprobs en formato CSR. (hecho)
- Las notas de lanzamiento mencionan la eliminación de varias variables de entorno. (hecho)

## Cosas útiles
- API de Python para definir y optimizar LLMs en GPUs NVIDIA. (hecho)
- Documentación nueva sobre eventos de finalización de host. (hecho)
- No se identifican modelos gratuitos, APIs gratuitas ni herramientas gratuitas listas para usar en este material. (hecho)

## Avisos
- Requiere GPUs NVIDIA (CUDA) y arquitecturas específicas como Blackwell o Rubin para muchas optimizaciones nuevas. (hecho)
- No es una herramienta para conectarse a APIs de IA gratuitas; es para ejecutar modelos propios en hardware propio. (hecho, según el propósito del repositorio)
- La licencia de los archivos nuevos es Apache-2.0. (hecho)
- Muchos cambios son internos y de bajo nivel (kernels de GPU), por lo que no son directamente reutilizables sin conocimiento de CUDA y C++. (hecho)
- El repositorio es grande y complejo, por lo que probablemente no sea adecuado para proyectos simples de automatización o apps web ligeras. (sin confirmar)

## ¿Sirve para sus proyectos?
No. Sus proyectos son personales con IA gratis (conectores a APIs, modelos propios), apps web y automatizaciones. TensorRT-LLM requiere GPUs NVIDIA y está diseñado para servir modelos de lenguaje en infraestructura propia, no para usar APIs gratuitas ni para desarrollar apps web sencillas.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
