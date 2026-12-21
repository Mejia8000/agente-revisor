# NVIDIA/TensorRT-LLM

_Se revisaron los cambios: 6 commits, 42 archivos._

EN UNA LÍNEA: TensorRT-LLM de NVIDIA agregó soporte para gRPC, un nuevo núcleo para calcular probabilidades de solicitud y más detalle en el monitoreo de memoria para IA en GPUs NVIDIA.

UTILIDAD: media

## Qué es
- TensorRT-LLM es un repositorio de NVIDIA con 15,315 estrellas. (hecho)
- Ofrece una API de Python para definir modelos de lenguaje grandes (LLM). (hecho)
- Soporta optimizaciones para inferencia eficiente en GPUs NVIDIA. (hecho)
- Incluye componentes en Python y C++ para ejecutar inferencia. (hecho)

## Qué cambió
- Se agregó gRPC (versión v1.84.5) como dependencia externa, junto con c-ares y zlib. (hecho)
- Se agregó la opción de compilación TRTLLM_ENABLE_ENGINE_GRPC, desactivada por defecto, para construir gRPC sin cifrado (insecure). (hecho)
- Se agregó un núcleo Triton para calcular prompt logprobs de forma secuencial (streaming). (hecho)
- Se amplió el monitor de memoria para registrar más espacios de trabajo: atención, FMHA, prefijos compartidos, haz (beam), GQA y mezcla de precisión. (hecho)
- Se actualizaron archivos de atribución y licencias de terceros (abseil-cpp, c-ares, grpc, protobuf, zlib, xxhash y otros). (hecho)
- Se agregaron pruebas para monitoreo de memoria y reducción de probabilidades de solicitud. (hecho)
- Se cambiaron requisitos de documentación (Sphinx versión menor a 9). (hecho)
- El soporte de gRPC está pensado para comunicación entre servicios de inferencia. (sin confirmar)
- Las mejoras en prompt logprobs reducen el uso de memoria GPU. (sin confirmar)

## Cosas útiles
- API de Python para LLMs (código abierto y gratis).
- Código del núcleo Triton para prompt logprobs (archivo sampler/ops/triton.py).
- Función reduce_prompt_logprobs para reducir probabilidades (archivo executor/logprobs.py).
- Opción para compilar gRPC estático sin cifrado (TRTLLM_ENABLE_ENGINE_GRPC).
- Ejemplos de runtimes de inferencia en Python y C++.

## Avisos
- Requiere GPUs NVIDIA para las optimizaciones de inferencia. (hecho)
- La opción de gRPC está desactivada por defecto. (hecho)
- Las dependencias de gRPC incluyen abseil-cpp, protobuf, c-ares y zlib. (hecho)
- Las licencias de terceros incluyen Apache 2.0, MIT, BSD y MPL 2.0. (hecho)
- gRPC se compila sin cifrado (insecure). (hecho)
- Algunas pruebas de CPU están exentas por fallos conocidos. (hecho)
- Usar gRPC sin cifrado en redes públicas puede ser un riesgo de seguridad. (sin confirmar)
- Usar GPUs NVIDIA puede tener costo de hardware o de nube. (sin confirmar)
- Las pruebas exentas de CPU pueden indicar inestabilidad en entornos sin GPU. (sin confirmar)

## ¿Sirve para sus proyectos?
No, en general no sirve directamente.
Sus proyectos son: proyectos personales con IA gratis (conectores a APIs, modelos propios), apps web y automatizaciones.
Razón: TensorRT-LLM está enfocado en optimizar inferencia en GPUs NVIDIA, no en conectores simples a APIs ni en apps web ligeras. Requiere GPU NVIDIA y conocimientos de compilación. Solo sería útil si tienen una GPU NVIDIA y quieren ejecutar modelos propios de forma eficiente. (sin confirmar que se ajuste a sus proyectos específicos)

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
