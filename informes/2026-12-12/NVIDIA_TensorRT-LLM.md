# NVIDIA/TensorRT-LLM

_Se revisaron los cambios: 39 commits, 300 archivos._

EN UNA LÍNEA:
Motor de inferencia de alto rendimiento de NVIDIA para GPUs avanzadas, actualizado con balanceo dinámico de expertos (Adaptive EPLB), soporte para el modelo Inkling-2-Small en arquitectura Blackwell y mejoras en kernels de atención.

UTILIDAD:
Baja

## Qué es
TensorRT-LLM es una biblioteca y entorno de ejecución (en Python y C++) desarrollada por NVIDIA para optimizar, compilar y ejecutar modelos de lenguaje grandes (LLMs) con la máxima velocidad en procesadores gráficos (GPUs) de NVIDIA, enfocada principalmente en entornos de servidores y centros de datos.

## Qué cambió
- **Soporte para el modelo Inkling-2-Small:** Se incorporó una guía y el código necesario para ejecutar `thinkingmachines/Inkling-2-Small` (modelo de mezcla de expertos o MoE de 594 mil millones de parámetros totales) en sistemas con 4 GPUs NVIDIA GB300 (SM103), usando paralelismo de tensores y de expertos (TP4/EP4).
- **Balanceador de carga adaptativo (Adaptive EPLB):** Se añadieron nuevos kernels en C++/CUDA y operadores de PyTorch que analizan el tráfico de generación y replican automáticamente los expertos más usados en ranuras de memoria libres entre GPUs para evitar cuellos de botella (probado con DeepSeek-V4 y Kimi K3.1 en arquitecturas Blackwell/Rubin).
- **Correcciones en el muestreo codicioso (*greedy*):** Ajuste en los kernels de muestreo para desempatar tokens con valores idénticos de manera determinista, imitando el comportamiento exacto de `torch.argmax`.
- **Probabilidades logarítmicas (*logprobs*) en decodificación especulativa:** Ahora se pueden extraer las probabilidades token por token del modelo principal cuando se utilizan métodos de aceleración especulativa (MTP, Eagle3, DFlash, DSpark).
- **Reorganización modular de FlashInfer / PrimTS:** El código interno de atención dispersa se reestructuró en módulos independientes (`variants/`, `common/`, `device/`).
- **Mejoras en DeCo-Attention y Muse Spark Open:** Soporte para formatos numéricos MXFP8 y compensación NVFP4 de 256 canales, además de permitir que el modelo borrador (*drafter*) comparta la memoria del caché KV con el backend `TRTLLM`.
- **Limpieza de componentes obsoletos:** Se eliminaron pruebas huérfanas de modelos antiguos y se retiró el frontend gRPC antiguo en favor del servidor compatible con la API de OpenAI.

## Cosas útiles
- **Ejemplos de configuración para servidores:** Archivos YAML y scripts en Python para levantar servidores compatibles con la API de OpenAI (`trtllm-serve`) que incluyen extracción estructurada de razonamiento (*reasoning_content*) y llamadas a funciones (*tool calling*).
- **Algoritmo de balanceo de flujo de red en C++:** En `adaptiveEplbShareSolverOp.cpp` se incluye una implementación de flujo máximo (algoritmo de Dinic) y bisección numérica para repartir carga de matrices entre nodos, reutilizable como referencia técnica.

## Avisos
- **Requisitos de hardware inaccesibles para uso personal:** Las funciones añadidas (NVFP4, MXFP8, MegaMoE, Inkling-2-Small) exigen GPUs de nivel empresarial de última generación (Blackwell SM100/SM103/SM120 o Rubin SM107) conectadas por NVLink de alta velocidad.
- **Licencia:** Apache-2.0 (código abierto).
- **Restricciones y estado experimental:** Muchas funciones nuevas son prototipos y tienen limitaciones estrictas (por ejemplo, el soporte de Inkling-2 solo admite texto, rechaza imágenes y requiere desactivar grafos CUDA y reutilización de caché).

## ¿Sirve para sus proyectos?
No.
Para proyectos personales orientados a conectar APIs gratuitas, crear aplicaciones web o automatizaciones, TensorRT-LLM añade una complejidad técnica innecesaria y exige hardware especializado que no está al alcance de un entorno doméstico o de bajo costo. Si necesita ejecutar modelos propios en su equipo, opciones como Ollama o llama.cpp son mucho más sencillas de integrar; y si sus proyectos se conectan a APIs externas (como Gemini, Groq u OpenAI), no necesita compilar ni optimizar motores de GPU locales.
