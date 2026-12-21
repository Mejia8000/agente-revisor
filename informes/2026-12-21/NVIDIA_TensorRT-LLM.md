# NVIDIA/TensorRT-LLM

_Se revisaron los cambios: 68 commits, 300 archivos._

EN UNA LÍNEA: El repositorio NVIDIA/TensorRT-LLM recibió muchos cambios de optimización, kernels para GPUs NVIDIA, soporte para nuevos modelos y herramientas experimentales de recarga en caliente del forward.

UTILIDAD: alta

## Qué es
- TensorRT-LLM es un repositorio de NVIDIA con una API de Python para definir modelos de lenguaje grandes (LLMs) y optimizaciones para inferencia eficiente en GPUs NVIDIA. (hecho)
- Tiene 15,327 estrellas. (hecho)
- Incluye componentes para crear runtimes de Python y C++ que orquestan la ejecución de inferencia. (hecho)

## Qué cambió
- Se actualizó la versión de 1.4.0rc8 a 1.4.0rc9 en README.md y examples/constraints.txt. (hecho)
- Se modificaron y agregaron muchos archivos de código C++ y Python, incluyendo kernels de atención, MoE, KV cache y modelos como Qwen4, Ergo, Nemotron Shortcut, MiniMax-M3, Kimi K3.1 y Muse Spark Open. (hecho)
- Se eliminó el archivo flashinfer_trtllm_gen.py; las notas de lanzamiento indican que la librería FMHA flashinfer_trtllm_gen fue removida y las capas ahora usan la librería nativa trtllm_gen. (hecho)
- Se agregó soporte para Amazon Ergo en Modeling V2 con MXFP4 en SM103, caché KV FP8 y DSpark. (hecho)
- Se agregó documentación nueva: features/kda-2fp4-replay.md y features/forward-hot-reload.md. (hecho)
- Se agregó examples/forward_hot_reload con scripts de cliente y verificación en GPU. (hecho)
- Se actualizaron imágenes de Docker y configuraciones de Jenkins. (hecho)
- Se actualizaron dependencias en security_scanning. (hecho)

Suposiciones (sin confirmar):
- Que todos los cambios están listos para producción en la rama principal. (sin confirmar)
- Que cada cambio marcado como [perf] mejora el rendimiento en todos los casos. (sin confirmar)
- Que los nuevos modelos funcionan en hardware que no sea NVIDIA. (sin confirmar)

## Cosas útiles
- API de Python fácil de usar para definir LLMs. (hecho)
- Optimizaciones de inferencia para GPUs NVIDIA. (hecho)
- Runtimes de Python y C++ para orquestar inferencia. (hecho)
- Ejemplos de código en examples/forward_hot_reload para recarga en caliente del forward (cliente, verificación GPU, candidato identidad). (hecho)
- Documentación de características como KDA 2FP4 checkpoint replay y forward hot reload. (hecho)
- Lista de modelos soportados en docs/source/models/supported-models.md (incluye Ergo, Qwen4, Nemotron Shortcut, etc.). (hecho)

## Avisos
- Requiere GPUs NVIDIA (CUDA, TensorRT). (hecho)
- Algunos cambios son específicos de arquitecturas SM90, SM100, SM103, SM107 y SM120. (hecho)
- La versión es 1.4.0rc9 (release candidate), por lo que puede no ser estable. (hecho)
- La librería flashinfer_trtllm_gen fue removida; se debe usar trtllm_gen. (hecho)
- Algunas funciones son prototipo o experimental (por ejemplo, forward hot reload y split encode de caché de tokenización). (hecho)
- La licencia principal no se muestra en el material proporcionado; solo se ven licencias de terceros en ATTRIBUTIONS-Python.md. (sin confirmar)
- No se mencionan costos en el material. (sin confirmar)

## ¿Sirve para sus proyectos?
Sí, si sus proyectos personales con IA gratis, apps web o automatizaciones usan GPUs NVIDIA y quieren ejecutar LLMs con inferencia optimizada. No sirve si no tienen GPU NVIDIA o si buscan una solución que no requiera instalar TensorRT y CUDA.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
