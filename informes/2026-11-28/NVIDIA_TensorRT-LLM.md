# NVIDIA/TensorRT-LLM

_Se revisaron los cambios: 6 commits, 300 archivos._

EN UNA LÍNEA: Motor especializado de NVIDIA para optimizar y servir modelos de inteligencia artificial a máxima velocidad en tarjetas gráficas avanzadas.

UTILIDAD: Baja

## Qué es
Es un conjunto de herramientas y código en Python y C++ creado por NVIDIA para compilar, optimizar y ejecutar modelos de lenguaje grandes (LLM) y modelos de generación visual en servidores que cuentan con tarjetas gráficas (GPU) NVIDIA.

## Qué cambió
- **Ahorro de memoria en MiniMax-M3:** Se añadió soporte para transferir parte de la memoria intermedia (*KV cache offload*) de la tarjeta gráfica a la memoria RAM del sistema en el modelo MiniMax-M3, permitiendo reutilizar bloques de texto previo.
- **Tuberías opcionales en Modeling V2:** Se integró soporte inicial para los modelos visuales MiniMax-H3 y FastH3 bajo la nueva estructura "Modeling V2".
- **Mejoras en modelos de imagen (VisualGen):** Los modelos FLUX.1 y FLUX.2 ahora pueden capturar bloques individuales del transformador mediante gráficos de CUDA (*CUDA graphs*) junto con *Cache-DiT*, mejorando la velocidad.
- **Ajustes en MegaMoE:** Se actualizaron componentes internos y programadores de ejecución para arquitecturas de GPU recientes (SM107 / Rubin).
- **Cambio que rompe compatibilidad anterior (*Breaking change*):** Se eliminaron archivos y rutas de importación antiguos que se mantenían por compatibilidad (por ejemplo, `tensorrt_llm.lora_helper`, `tensorrt_llm.lora_manager`, `tensorrt_llm._common`). Usar estas rutas viejas ahora provocará un error de importación.
- **Documentación:** Se publicó un artículo técnico detallando la arquitectura "Modeling V2", pensada para aislar el código de cada modelo y facilitar la programación asistida por agentes.

## Cosas útiles
- **Código abierto:** Todo el código fuente está disponible y se distribuye bajo licencia Apache 2.0.
- **Ejemplos de servicio:** Incluye scripts y comandos como `trtllm-serve` para montar servidores locales compatibles con interfaces tipo OpenAI.

## Avisos
- **Requisitos de hardware:** Requiere computadoras o servidores con tarjetas gráficas NVIDIA potentes; muchas de las optimizaciones recientes están diseñadas para arquitecturas empresariales modernas (Blackwell o Rubin).
- **Ruptura de código previo:** Si se actualiza desde versiones anteriores, cualquier script que importe módulos antiguos de LoRA o adaptadores fallará y requerirá actualizar las rutas de importación.
- **Restricciones de licencias de modelos:** Aunque este software es libre, algunos modelos soportados (como MiniMax-H3) poseen términos de licencia propios con restricciones territoriales.
- **Complejidad:** La instalación, compilación y configuración de entornos CUDA y TensorRT es avanzada y propensa a fallos si no se cuenta con los controladores exactos.

## ¿Sirve para sus proyectos?
**No.**
Tus proyectos se enfocan en conectar APIs gratuitas, desarrollo de aplicaciones web y automatizaciones. TensorRT-LLM está diseñado para infraestructura pesada: montar servidores dedicados para procesar modelos propios en tarjetas gráficas NVIDIA de alto rendimiento. Para consumir APIs existentes o hacer automatizaciones ligeras, este proyecto añade una complejidad técnica y requerimientos de hardware innecesarios (asumiendo que tus proyectos no requieren desplegar servidores con GPUs NVIDIA dedicadas de gama alta, *sin confirmar*).
