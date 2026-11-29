# NVIDIA/TensorRT-LLM

_Se revisaron los cambios: 9 commits, 95 archivos._

EN UNA LÍNEA: NVIDIA TensorRT-LLM cambió su código interno C++ para inferencia de LLMs en GPUs NVIDIA, agregó soporte para repetición KDA MTP en modelos Kimi K3 y reorganizó los middlewares de sus servidores web.

UTILIDAD: media

## Qué es
- TensorRT-LLM es una librería de NVIDIA para definir y ejecutar modelos de lenguaje grandes (LLMs) de forma eficiente en GPUs NVIDIA. (hecho)
- Tiene una API de Python y componentes en C++ y Python para orquestar la inferencia. (hecho)
- Tiene 15156 estrellas en el repositorio. (hecho)

## Qué cambió
- Se reorganizó el código C++ del gestor de lotes y del ejecutor en bibliotecas estáticas más pequeñas. (hecho)
- Se agregó gestión de memoria de trabajo (workspace) para la fase de contexto de atención. (hecho)
- Se separó la lógica de geometría de escalas Sage en archivos nuevos. (hecho)
- Se agregó kernels CuTe DSL para repetición KDA MTP en modelos Kimi K3. (hecho)
- Se agregó soporte para expansión de entrada NVFP4 pre-cuantificada en redes MoE. (hecho)
- Se creó el paquete tensorrt_llm/serve/middleware/ con middlewares ASGI para tiempo de llegada y métricas de rendimiento. (hecho)
- Se movieron middlewares existentes a ese paquete y se agregó register.py para usarlos en ambos servidores web. (hecho)
- Se actualizaron dependencias: msgspec de 0.22.0 a 0.23.0 y uvicorn de 0.54.0 a 0.55.0 (ahora requiere Python 3.11 o superior). (hecho)
- Se renombró una prueba de carpeta single_gpu a carpeta disaggregation. (hecho)
- Se agregaron pruebas para KDA MTP replay. (hecho)

## Cosas útiles
- API de Python para definir LLMs y ejecutar inferencia en GPUs NVIDIA. (hecho)
- Servidores web OpenAI (OpenAIServer y OpenAIDisaggServer) con middleware ASGI. (hecho)
- Ejemplos de código en C++ y Python para atención, MoE y caché KV. (hecho)
- Licencia Apache 2.0 en los archivos nuevos. (hecho)

## Avisos
- Requiere GPUs NVIDIA con CUDA. (hecho)
- Algunas funciones nuevas (KDA MTP replay) requieren GPU SM100/SM103 y CUTLASS DSL. (hecho)
- uvicorn 0.55.0 requiere Python >= 3.11. (hecho)
- Los cambios en C++ requieren recompilar la biblioteca para usarlos. (sin confirmar)
- No es una librería ligera; está orientada a inferencia de alto rendimiento en servidores con GPU NVIDIA. (sin confirmar)

## ¿Sirve para sus proyectos?
No. Está diseñado principalmente para inferencia de alto rendimiento en GPUs NVIDIA, no para conectores de API ligeros ni automatizaciones sencillas. Para proyectos personales gratuitos sin GPU NVIDIA no es adecuado; para apps web requiere integrar sus servidores con hardware NVIDIA y configuración avanzada. (sin confirmar)

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
