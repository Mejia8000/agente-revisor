# NVIDIA/TensorRT-LLM

_Se revisaron los cambios: 15 commits, 111 archivos._

EN UNA LÍNEA: TensorRT-LLM de NVIDIA actualizó su documentación y código con un ciclo de puntos de control experimental, soporte para más GPUs y cambios en LoRA y modelos de visión.

UTILIDAD: media

## Qué es
- TensorRT-LLM es una biblioteca de NVIDIA para ejecutar modelos de lenguaje grandes (LLMs) de forma eficiente en GPUs NVIDIA.
- Proporciona una API de Python para definir LLMs y optimizaciones de inferencia.
- Incluye componentes para crear entornos de ejecución en Python y C++ que organizan la inferencia.
- El repositorio tiene 15,201 estrellas.
- Los archivos muestran licencia Apache-2.0.

## Qué cambió
- Se agregó un prototipo experimental llamado "Resident Checkpoint Lifecycle" para guardar y restaurar el estado de la inferencia en un solo nodo con MPI. Requiere variables de entorno específicas, autenticación HMAC y un solo frontend HTTP. No incluye captura ni restauración de procesos, ni un coordinador Snapshot; se necesita un controlador externo. (sin confirmar que funcione en producción sin cambios)
- La guía de despliegue de Muse Spark Open ahora también cubre GPUs B200 (SM100), además de GB300 NVL (SM103). Ese modelo es un MoE disperso de 816B-A42B, multimodal, con hasta 1 millón de tokens de contexto.
- Los adaptadores DoRA ahora se rechazan al cargarlos en el backend PyTorch. Antes se cargaban pero se ignoraba el vector de magnitud. Se debe fusionar DoRA con los pesos base o usar un adaptador LoRA normal.
- Se agregó soporte para insertar embeddings de imagen y video precomputados en Qwen-VL y Qwen3-VL, con validación de rejillas, temporización de video y posiciones mRoPE.
- Hubo cambios en la atención FlashInfer con captura de gráficos CUDA y limpieza de planes.
- Hubo cambios en el manejo de logits de contexto y filas del muestrador.
- Se actualizaron dependencias en archivos poetry.lock (por ejemplo, Ray, cryptography, huggingface-hub, SQLAlchemy, zstandard, opentelemetry, boto3, botocore, faiss-cpu, nccl-extensions, nvidia-cudnn-frontend).
- Se agregaron pruebas para puntos de control, embeddings externos, cuantización MoE y modelos de visión.

## Cosas útiles
- Código de ejemplo en Python para validación de puntos de control (checkpoint_probe_sampling_params).
- Documentación de despliegue para Muse Spark Open en GPUs Blackwell.
- Rutas de API para puntos de control: /checkpoint/status, /checkpoint/prepare_capture, /checkpoint/validate_runtime, /checkpoint/activate, /checkpoint/abort_operation.
- Script de reporte de I/O de puntos de control (checkpoint_io_report.py).
- Ejemplos de código para embeddings de imagen y video precomputados en Qwen-VL.
- Licencia Apache-2.0 (gratis para usar).

## Avisos
- Requiere GPUs NVIDIA y CUDA (Driver 580 o posterior para Muse Spark Open).
- El ciclo de puntos de control es experimental y solo soporta un perfil limitado: un nodo, MPI TP1 o TP2, denso Qwen3, PP1/CP1, un frontend HTTP.
- No soporta multi-nodo, Ray, cambios de topología ni recuperación in situ tras fallo.
- DoRA ya no es soportado; hay que fusionar los pesos o usar LoRA normal.
- FP8 de caché KV es requerido en algunas configuraciones (SM103 con prefill por fragmentos o reuso de bloques).
- B200 tiene menos memoria por GPU que GB300, lo que limita la caché KV y la decodación especulativa.
- Algunas pruebas y rutas están marcadas como prototype o experimental.

## ¿Sirve para sus proyectos?
Sí, si tienen una GPU NVIDIA y quieren servir sus propios modelos de IA localmente en proyectos personales, apps web o automatizaciones, y pueden manejar la complejidad de configuración.
No, si no tienen GPU NVIDIA o buscan algo sencillo para conectarse a APIs gratuitas de IA sin instalar software complejo.
Por qué: TensorRT-LLM está optimizado para inferencia en GPUs NVIDIA y permite ejecutar modelos propios, pero no es un conector a APIs externas ni es ligero para automatizaciones simples.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
