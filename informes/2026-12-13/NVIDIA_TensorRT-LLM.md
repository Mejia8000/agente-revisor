# NVIDIA/TensorRT-LLM

_Se revisaron los cambios: 4 commits, 64 archivos._

EN UNA LÍNEA: TensorRT-LLM añade soporte para el modelo de simulación robótica de video Cosmos3 Nano Sim Bimanual y corrige errores de contexto en CUDA.

UTILIDAD: Baja

## Qué es
TensorRT-LLM es un conjunto de herramientas y biblioteca de NVIDIA optimizada para ejecutar modelos de lenguaje grande (LLM) y modelos visuales de forma rápida y eficiente en tarjetas gráficas (GPU) de NVIDIA.

## Qué cambió
- **Nuevo modelo soportado (Cosmos3 Nano Sim Bimanual):** Se integró el modelo `nvidia/Cosmos3-Nano-Sim-Bimanual` y un flujo especializado (`Cosmos3SimPipeline`). Este modelo genera video paso a paso (por bloques o "chunks") a partir de una primera imagen fija y una serie de acciones programadas (por ejemplo, para simular movimientos de brazos robóticos).
- **Decodificación y memoria eficientes:** Permite decodificar fotogramas en tiempo real mientras se generan e incluye configuraciones de caché (K/V cache) para reutilizar contexto temporal. También se agregó la opción de usar una segunda GPU dedicada únicamente a decodificar imágenes.
- **Configuración y ejemplos nuevos:** Se añadió el archivo de configuración `cosmos3-nano-sim-1gpu.yaml` y parámetros en el script de ejemplo `cosmos3.py` y en `trtllm-serve` para probar este modelo vía comando o API HTTP.
- **Corrección técnica en CUDA:** Se corrigió un error que provocaba fallos al consultar la ocupación del hardware (`HardwareInfo`) asegurando que exista un contexto activo de CUDA antes de ejecutar ciertas consultas.
- **Mantenimiento interno:** Actualización de dependencias fijadas (archivos `.lock`) y tiempos de pruebas automatizadas.

## Cosas útiles
- **Ejemplo de configuración para despliegue:** El archivo `examples/visual_gen/configs/cosmos3-nano-sim-1gpu.yaml` muestra exactamente qué parámetros de memoria de GPU, backend de atención (`CUDNN` o `TRTLLM`) y tamaños de fotograma se requieren para ejecutar este tipo de modelos de video causal en una sola GPU.
- **Ejemplo de llamada API:** La documentación en `examples/visual_gen/serve/README.md` incluye comandos en Bash (`curl` y `jq`) para enviar imágenes codificadas en base64 y trayectorias de acciones a un servidor local `trtllm-serve`.

## Avisos
- **Requisitos de hardware muy exigentes:** Requiere tarjetas gráficas NVIDIA modernas con soporte para CUDA (y con memoria VRAM suficiente para modelos de video y cálculo matricial pesado). (Sin confirmar: es muy probable que una GPU de gama baja o de consumo básico no tenga memoria suficiente para ejecutar este modelo de video sin desbordar la memoria).
- **Limitaciones técnicas específicas del nuevo modelo:**
  - Solo admite los motores de atención `CUDNN` o `TRTLLM`.
  - No admite paralelismo de tensores (TP), paralelismo CFG ni modelos con cuantización estática FP8.
  - El resultado de la simulación de video por acciones solo se entrega en formato de datos de tensores (`.safetensors`), rechazando peticiones que pidan descarga directa en `.mp4` o `.avi`.
- **Licencia:** El código se distribuye bajo la licencia Apache 2.0 de código abierto.

## ¿Sirve para sus proyectos?
No.
Los proyectos indicados consisten en automatizaciones, aplicaciones web cotidianas y conectores con APIs gratuitas o modelos ligeros. Este repositorio y esta actualización están orientados a infraestructura de alto rendimiento, simulación de robótica y generación pesada de video que requieren hardware dedicado de NVIDIA (servidores o GPUs costosas), por lo que no aporta valor práctico a flujos de trabajo web básicos ni a integraciones con APIs gratuitas.
