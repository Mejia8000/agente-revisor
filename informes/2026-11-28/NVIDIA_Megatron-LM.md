# NVIDIA/Megatron-LM

_Se revisaron los cambios: 3 commits, 17 archivos._

EN UNA LÍNEA: Megatron-LM añade soporte para entrenar capas Mamba usando cuDNN en chips avanzados NVIDIA Blackwell y optimiza operaciones de memoria distribuida.
UTILIDAD: Baja

## Qué es
Megatron-LM es un sistema de código abierto creado por NVIDIA para entrenar modelos de inteligencia artificial gigantescos repartiendo el trabajo entre decenas, cientos o miles de tarjetas gráficas (GPUs) de alto rendimiento.

## Qué cambió
- **Nuevo motor para Mamba:** Se implementó una opción (`mamba_kernel_backend='cudnn'`) que permite usar cuDNN para entrenar capas Mamba-2 en lugar de Triton.
- **Corrección en capas de atención CSA:** Se aseguró de que ciertos parámetros de posición (`ape`) estén preparados y cargados antes de procesar secuencias empaquetadas en `forward_packed`.
- **Mejora en memoria distribuida:** En el sistema experimental de paralelismo (FSDP / `DBuffer`), ahora se registran los búferes de entrada dentro de la memoria simétrica de NCCL durante la recolección de datos (`allgather`).
- **Pruebas para hardware nuevo:** Se añadieron pruebas de validación específicas para servidores con arquitectura NVIDIA Blackwell (GB200).

## Cosas útiles
- **Ejemplo técnico de cuDNN:** El archivo `cudnn_ssd.py` muestra cómo conectar operaciones de cuDNN Graph API y Mamba-2 con PyTorch, lo cual sirve de referencia técnica para programadores de bajo nivel en CUDA/C++.
- *(No incluye modelos listos para usar, herramientas gratis ni APIs que se puedan consumir directamente).*

## Avisos
- **Hardware muy específico y costoso:** La nueva función de Mamba con cuDNN requiere estrictamente GPUs con arquitecturas SM100, SM103 o SM107 (NVIDIA Blackwell, como las GB200); si se ejecuta en otras tarjetas, da error.
- **Límites de configuración:** Solo funciona con dimensiones fijas específicas (dimensión del cabezal en 64 y dimensión del estado en 128).
- **Dependencias de software:** Exige instalar bibliotecas avanzadas como `nvidia-cudnn-frontend[cutedsl] >= 1.33.0` y `causal-conv1d`.
- **Licencia:** Megatron-LM usa una licencia de código abierto de NVIDIA (sin confirmar el texto íntegro en estos commits específicos, pero históricamente bajo licencia permisiva BSD/Apache-like).

## ¿Sirve para sus proyectos?
No. Sus proyectos son aplicaciones web, automatizaciones y conectores con IA gratuita. Megatron-LM está pensado para entrenar modelos desde cero en centros de datos con supercomputadoras de millones de dólares; no sirve para correr modelos pequeños en servidores estándar ni para crear integraciones con APIs externas.
