# NVIDIA/TensorRT-LLM

_Se revisaron los cambios: 14 commits, 300 archivos._

EN UNA LÍNEA: NVIDIA publicó cambios en TensorRT-LLM que añaden kernels para GPUs nuevas, soporte para Mistral Large 4 y mejoras en la caché KV y el protocolo de control.

UTILIDAD: media

## Qué es
TensorRT-LLM es una biblioteca de NVIDIA con API de Python para definir modelos de lenguaje grandes (LLM) y ejecutar inferencia eficiente en GPUs NVIDIA. Incluye runtimes en Python y C++. El repositorio tiene 15 330 estrellas. (hecho)

## Qué cambió
- Se agregaron archivos de kernels para "draft MoE" en arquitectura SM103 (más de 1000 líneas de código CUDA). (hecho)
- Se modificó el gestor de caché KV versión 2 con anticipación de memoria (prefetch), control de eventos CUDA y vinculación a nodos NUMA. (hecho)
- Se actualizó el protocolo de control de la versión 1.3 a la 1.4, incluyendo nuevos mensajes de metadatos de runtime y supresión de tokens. (hecho)
- Se agregó soporte para el modelo Mistral Large 4 en arquitecturas SM103 y SM107, con nuevos kernels de atención y MoE. (hecho)
- Se actualizaron archivos de integración continua (Jenkins/Slurm) con control de tiempos de espera y metadatos de trabajos. (hecho)
- Se actualizaron dependencias en archivos poetry.lock de seguridad (por ejemplo, pyarrow, fastapi, boto3). (hecho)
- La documentación describe consultas de admisión para caché KV, enrutamiento consciente de trabajo y ejemplos YAML. (hecho)

Suposiciones (sin confirmar):
- Los cambios marcados como "perf" mejoran el rendimiento real de inferencia. (sin confirmar)
- El soporte para Mistral Large 4 está listo para usar en producción. (sin confirmar)
- Las actualizaciones de dependencias corrigen problemas de seguridad. (sin confirmar)

## Cosas útiles
- API de Python para definir y ejecutar LLMs en GPUs NVIDIA. (hecho)
- Código fuente en C++ y CUDA reutilizable para kernels MoE y caché KV. (hecho)
- Documentación con ejemplos de configuración YAML para conectores de caché KV. (hecho)
- Ejemplo de generación de video con parámetro --num_frames. (hecho)
- Licencia Apache 2.0 (uso gratuito). (hecho)

## Avisos
- Requiere hardware NVIDIA GPU; algunas funciones solo funcionan en arquitecturas nuevas (SM103, SM107). (hecho)
- Licencia Apache 2.0. (hecho)
- El código es avanzado (C++, CUDA, Triton) y no es apto para principiantes. (hecho)
- Algunas opciones de caché KV están marcadas como "prototype". (hecho)
- No se mencionan costos del software, pero se necesita hardware NVIDIA. (hecho)

## ¿Sirve para sus proyectos?
No. Sus proyectos son personales con IA gratis, conectores a APIs, apps web y automatizaciones. TensorRT-LLM está enfocado en inferencia optimizada para GPUs NVIDIA, requiere hardware específico y conocimientos avanzados. No es una herramienta ligera para conectar APIs gratuitas ni para automatizaciones web simples. (hecho, según la descripción del repositorio)

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
