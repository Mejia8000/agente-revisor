# NVIDIA/TensorRT-LLM

_Se revisaron los cambios: 40 commits, 300 archivos._

EN UNA LÍNEA: Actualización del motor de inferencia de NVIDIA con mejoras para arquitecturas Blackwell/GB300, optimizaciones en modelos MoE (como DeepSeek-V4.1) y ajustes internos de atención rápida.

UTILIDAD: Baja

## Qué es
TensorRT-LLM es un programa de NVIDIA pensado para optimizar y ejecutar modelos de lenguaje grandes (LLMs) con la máxima velocidad posible en tarjetas gráficas (GPUs) de la marca NVIDIA. Está orientado principalmente a servidores y centros de datos.

## Qué cambió
- **Nuevas optimizaciones para hardware avanzado:** Se agregaron configuraciones específicas para chips recientes de gama alta (GB300 / arquitectura Blackwell), optimizando modelos enormes como DeepSeek-V4.1 en formatos de alta compresión (NVFP4 y FP8).
- **Mejoras en capas de atención (FMHA):** Se reestructuró la selección de librerías internas de atención para permitir elegir qué implementación usar por capa o modelo.
- **Ajustes en modelos de Mezcla de Expertos (MoE):** Se corrigieron bloqueos de memoria y problemas de balanceo en enrutadores rápidos (CuTe-DSL, MegaMoE) y se mejoró la distribución de expertos entre tarjetas gráficas.
- **Correcciones en operaciones matemáticas y cuantización:** Se arreglaron límites de filas en el kernel de escalado (`preQuantScaleKernel.cu`) y tolerancias numéricas en operaciones de multiplicación de matrices (GEMM).
- **Limpieza interna:** Se eliminaron scripts antiguos de compilación incremental (`rebuild.py`) y se corrigió el modo de ejecución en un solo proceso (`single-process`) para el servidor `trtllm-serve`.

## Cosas útiles
- **Ejemplos de kernels de alto rendimiento:** Para quien programe en CUDA o Triton a bajo nivel, los archivos añadidos contienen implementaciones de referencia de cuantización y cálculo tensorial.
- **Código abierto:** El proyecto completo está disponible bajo licencia libre (Apache-2.0), lo que permite inspeccionar cómo optimiza NVIDIA sus modelos.

## Avisos
- **Requisitos de hardware extremos:** La gran mayoría de las mejoras de esta versión están diseñadas para GPUs empresariales (H100, GB300, Blackwell) y clústeres de varios nodos.
- **Licencia:** Apache-2.0 (código abierto y gratuito).
- **Costos:** El software no cuesta dinero, pero el hardware necesario para aprovecharlo o el alquiler de servidores con estas GPUs es muy costoso.
- **Complejidad:** Su instalación, compilación y despliegue son técnicamente difíciles comparados con alternativas estándar.

## ¿Sirve para sus proyectos?
**No.** 
Para crear proyectos personales usando APIs gratuitas, pequeños modelos locales, páginas web o automatizaciones, esta herramienta no es adecuada. Si usas APIs externas gratuitas, los proveedores ya se encargan de la infraestructura. Si vas a correr modelos por tu cuenta en ordenadores normales o servidores económicos, alternativas como Ollama o llama.cpp son mucho más sencillas, compatibles y ligeras; TensorRT-LLM está pensado para entornos industriales con tarjetas de video de centro de datos.
