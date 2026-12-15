# NVIDIA/TensorRT-LLM

_Se revisaron los cambios: 68 commits, 300 archivos._

EN UNA LÍNEA: TensorRT-LLM es una herramienta de NVIDIA para ejecutar modelos de lenguaje grandes rápido en GPUs NVIDIA.

UTILIDAD: alta

## Qué es
- TensorRT-LLM es un repositorio público de NVIDIA en GitHub con 15,271 estrellas (hecho).
- Tiene una API de Python para definir modelos de lenguaje grandes (LLMs) (hecho, según la descripción del repositorio).
- Incluye optimizaciones para hacer inferencia eficiente en GPUs NVIDIA (hecho, según la descripción).
- Contiene componentes en Python y C++ para crear tiempos de ejecución que coordinan la inferencia (hecho, según la descripción).
- Soporta modelos visión-lenguaje (multimodales) y técnicas como decodificación especulativa y cuantización (hecho, según los cambios listados).
- Algunos archivos tienen licencia Apache-2.0 (hecho, se ve en los archivos agregados).

## Qué cambió
- Se agregaron kernels para GPUs NVIDIA Blackwell (SM103), como atención CSA2 y gather-RMSNorm (hecho, según los commits).
- Se agregó soporte para modelos multimodales en Modeling V2 (MultimodalModelForCausalLM) (hecho, según los commits).
- Se corrigieron errores en trabajadores remotos, memoria, decodificación guiada y pools KV (hecho, según los commits).
- Se agregaron pruebas y documentación para modelos como DeepSeek, Qwen, Nemotron, Kimi K3.1 y FLUX (hecho, según los commits).
- Se actualizaron scripts de integración continua (CI), pruebas y listas de pruebas (hecho, según los archivos modificados).
- Se agregó una herramienta para auditar listas de pruebas inválidas (trtllm-invalid-case-cleanup) (hecho, según los archivos agregados).
- Se actualizó la documentación de despliegue para DeepSeek-R1 (hecho, según los archivos de documentación).
- Se agregaron campos para perfilado de Python (trazas de pila, formas de tensores, memoria) en el protocolo de control del motor (hecho, según control.proto).
- Se actualizaron dependencias en archivos poetry.lock (PyYAML, filelock, grpcio, uvicorn, entre otros) (hecho, según security_scanning).

## Cosas útiles
- API de Python gratuita y de código abierto para definir y optimizar LLMs (hecho).
- Ejemplos de código para conectores a APIs, modelos propios, apps web y automatizaciones (sin confirmar: el material menciona ejemplos en general, pero no lista ejemplos específicos reutilizables para esos proyectos).
- Herramientas de perfilado y monitoreo de memoria (hecho, según los cambios en el código y documentación).
- Scripts de CI y pruebas para validar modelos en GPUs NVIDIA (hecho, según los archivos de jenkins y pruebas).
- Soporte para cuantización (FP8, NVFP4, MXFP8) y atención dispersa (hecho, según los commits y documentación).

## Avisos
- Requiere GPUs NVIDIA para la inferencia optimizada (hecho, la descripción menciona GPUs NVIDIA; sin confirmar si funciona en CPU).
- Requiere instalar dependencias como PyTorch, CUDA y TensorRT (sin confirmar: no está explícito en el material proporcionado).
- Algunos cambios son para arquitecturas nuevas de NVIDIA (Blackwell, SM103) y pueden no aplicar a GPUs más antiguas (hecho, según los commits).
- La licencia visible en algunos archivos es Apache-2.0 (hecho; sin confirmar si aplica a todo el repositorio).
- Hay cambios que rompen compatibilidad (BREAKING) en el historial (hecho, según un commit mencionado).
- No hay costos directos por el software (sin confirmar: no se menciona costo en el material).
- La documentación y los mensajes de commit están en inglés (hecho, se observa en el material).

## ¿Sirve para sus proyectos?
Sí para proyectos personales con IA gratis que usen GPUs NVIDIA, conectores a APIs y modelos propios, porque ofrece una API de Python gratuita optimizada para inferencia de LLMs en hardware NVIDIA (sin confirmar: se infere de la descripción, no se probó con sus proyectos específicos).
No es ideal para apps web y automatizaciones que no usen GPUs NVIDIA, porque el valor principal está en la aceleración de GPU de NVIDIA (sin confirmar: se infere de la descripción).

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
