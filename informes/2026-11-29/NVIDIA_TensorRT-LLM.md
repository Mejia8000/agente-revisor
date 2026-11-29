# NVIDIA/TensorRT-LLM

_Se revisaron los cambios: 2 commits, 300 archivos._

EN UNA LÍNEA: TensorRT-LLM de NVIDIA agregó soporte para el modelo Kimi K3.1 Pro y nuevas métricas de transferencia de caché KV para GPUs NVIDIA.

UTILIDAD: baja

## Qué es
TensorRT-LLM es una biblioteca de NVIDIA para definir modelos de lenguaje grandes (LLMs) y ejecutar inferencia de forma eficiente en GPUs NVIDIA. Incluye una API de Python y componentes en C++ y Python para organizar la ejecución.

## Qué cambió
Hechos (lo que muestra el material):
- Se agregó soporte para el modelo Kimi K3.1 Pro (arquitectura KimiK31ForConditionalGeneration) mediante modeling_v2, con objetivos para GPUs GB300 (SM103) y Vera Rubin (SM107).
- Se agregó el archivo de configuración examples/configs/curated/kimi-k3.1-pro-dep16-dflash2.yaml.
- Se agregó la guía de despliegue docs/source/deployment-guide/deployment-guide-for-kimi-k3.1-pro-on-trtllm.md.
- Se agregaron métricas de transferencia de caché KV y observabilidad del ejecutor (commits #22083 y #22660).
- Se agregaron métricas de Prometheus para transferencias de caché KV, capacidad de niveles de caché y actividad de conversación.
- Se agregaron kernels nuevos en CuTe DSL y Triton para el indexador DSA y atención dispersa de Kimi K3.1.
- Se actualizaron pruebas unitarias, documentación, configuración de Grafana y archivos de integración continua (Jenkins).

Suposiciones (sin confirmar):
- Que las configuraciones de Kimi K3.1 Pro no listadas como validadas funcionan correctamente (sin confirmar).
- Que el overhead de las nuevas métricas de Prometheus es aceptable en producción (sin confirmar; el documento dice que no se ha medido).

## Cosas útiles
- API de Python de TensorRT-LLM para definir LLMs (código abierto, licencia Apache-2.0).
- Ejemplos de configuración YAML para servir Kimi K3.1 Pro en configuraciones agregadas y desdisgregadas.
- Ejemplo de código Python (quickstart.py) para usar LLM y SamplingParams.
- Comandos curl para probar endpoints de chat, razonamiento, llamadas a herramientas e imágenes.
- Modelos en Hugging Face: moonshotai/Kimi-K3.1-Pro y RadixArk/Kimi-K3.1-Dflash2-Preview (drafter para decodificación especulativa DFlash2).
- Código de kernels reutilizable en tensorrt_llm/_torch/modeling_v2/models/kimi_k31/kernels/.

## Avisos
- Requiere GPUs NVIDIA (las configuraciones validadas de Kimi K3.1 Pro usan GB300; se menciona soporte para SM103 y SM107).
- Requiere construir desde código fuente en el contenedor de desarrollo de TensorRT-LLM.
- Licencia: Apache-2.0 (se observa en los encabezados de los archivos).
- Kimi K3.1 Pro solo funciona a través de modeling_v2; no hay implementación integrada de respaldo.
- No se valida paralelismo por canalización, LoRA ni búsqueda por haz.
- La decodificación guiada (xgrammar) y DFlash2 con verificación por bloques no son compatibles juntas.
- Las métricas de Prometheus y el tablero de Grafana requieren instrumentación separada; crear el tablero no habilita la recolección de datos.
- Algunas pruebas de CI requieren clústeres multi-nodo con Slurm y GPUs NVIDIA, lo cual no aplica a entornos personales pequeños.

## ¿Sirve para sus proyectos?
No. Razón: los proyectos descritos (personales, IA gratis, conectores a APIs, apps web y automatizaciones) generalmente no requieren ni disponen de GPUs NVIDIA específicas ni de una instalación compleja desde código fuente. TensorRT-LLM es útil solo si se cuenta con hardware NVIDIA compatible y se quiere servir modelos propios de lenguaje con alta eficiencia.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
