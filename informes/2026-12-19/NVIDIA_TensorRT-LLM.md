# NVIDIA/TensorRT-LLM

_Se revisaron los cambios: 38 commits, 300 archivos._

EN UNA LÍNEA: TensorRT-LLM de NVIDIA es un motor de inferencia para modelos de lenguaje grande optimizado para GPUs NVIDIA, con muchas actualizaciones recientes en video, modelos multimodales y rendimiento.

UTILIDAD: baja

## Qué es
Hechos:
- TensorRT-LLM es un proyecto de NVIDIA con una API de Python para definir modelos de lenguaje grande (LLM) y hacer inferencia eficiente en GPUs NVIDIA.
- Incluye componentes en Python y C++ para organizar la ejecución de la inferencia.
- Tiene 15,308 estrellas en GitHub.
- Varios archivos de código tienen encabezados con licencia Apache-2.0.

Suposiciones (sin confirmar):
- Está pensado principalmente para servidores y centros de datos, no para uso personal sencillo.

## Qué cambió
Hechos:
- Se listan 38 commits desde la última revisión, con tipos como fix, feat, doc, infra, test y perf.
- Se agregó un blog sobre WinoVAE para codificación y decodificación de video más rápida en TensorRT-LLM.
- Se actualizaron reglas de código para modelos multimodales (imagen, video, audio) en Modeling V2.
- Se agregó un grupo de E/S remota asíncrona para el gestor de caché KV v2, con soporte para NIXL.
- Se agregó soporte para Ubuntu 26.04 y Python 3.14 en ARM64.
- Se agregó Model Streamer como política de carga de puntos de control (prototipo).
- Se agregó reutilización de objetos compilados de FlashInfer con ccache.

Suposiciones (sin confirmar):
- Estos cambios mejoran el rendimiento en GPUs NVIDIA recientes como H200 y B300.
- El soporte de video y multimodal está listo para usar en producción.

## Cosas útiles
- API de Python para LLMs en GPUs NVIDIA.
- Código abierto bajo licencia Apache-2.0.
- Ejemplos de código, pruebas y scripts de benchmark en el repositorio.
- Documentación de blog con mediciones de video (Sim-Bimanual).
- Soporte mencionado para modelos como Qwen, DeepSeek, MiniMax, Nemotron y GLM.

## Avisos
- Requiere GPU NVIDIA para funcionar.
- Requiere conocimientos avanzados de C++, Python, CUDA y servidores de inferencia.
- El software es de código abierto, pero el hardware NVIDIA puede tener costo.
- Muchos cambios son de infraestructura interna y pueden no ser relevantes para usuarios finales.
- Algunas funciones nuevas parecen ser prototipos (sin confirmar).

## ¿Sirve para sus proyectos?
No. Sus proyectos son personales con IA gratis, conectores a APIs, modelos propios, apps web y automatizaciones. TensorRT-LLM requiere GPU NVIDIA y está enfocado en optimizar la inferencia de modelos grandes en servidores, no en conectores simples a APIs ni automatizaciones web ligeras.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
