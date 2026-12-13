# NVIDIA/TensorRT-LLM

_Se revisaron los cambios: 3 commits, 81 archivos._

EN UNA LÍNEA:
Actualización de TensorRT-LLM que añade soporte optimizado para DeepSeek-V4.1 en GPUs avanzadas (SM120), optimiza el modelo visual MiniMax-H3 y evita que el servidor colapse ante errores numéricos en peticiones individuales.

UTILIDAD:
Baja

## Qué es
Es la biblioteca oficial de NVIDIA para optimizar y ejecutar modelos grandes de lenguaje (LLMs) a alta velocidad en tarjetas gráficas (GPUs) de la marca. Permite empaquetar y acelerar modelos usando formatos de precisión reducida (como FP8 o FP4) para entornos de producción de alto rendimiento.

## Qué cambió
- **Tolerancia a fallos numéricos (`fix`):** Antes, si una petición generaba números inválidos (como `NaN` o infinito por desbordamiento numérico), todo el servidor o proceso podía detenerse abruptamente (`assert`). Ahora, solo se marca como fallida esa petición concreta y el servidor sigue atendiendo a los demás usuarios.
- **Soporte para DeepSeek-V4.1 (`feat`):** Se agregó una implementación completa del modelo `DeepSeek-V4.1-Flash` adaptada a la arquitectura de hardware `sm_120` (tarjetas profesionales tipo RTX PRO 6000), usando formatos comprimidos MXFP4 y paralelismo entre 4 GPUs.
- **Optimizaciones en MiniMax-H3 (`perf`):** Se mejoró el rendimiento en modelos visuales/generativos MiniMax-H3 y FlashAttention-4 dividiendo mejor la carga de procesamiento en hardware nuevo (SM100).

## Cosas útiles
- **Código de gestión de errores numéricos:** Si construyes un servidor propio con PyTorch, las funciones `nonfinite_logit_rows` y `nonfinite_row_max` en el archivo `sampler_features.py` muestran cómo detectar filas con valores no finitos (`NaN` / `Inf`) en GPU sin congelar la ejecución.
- *(Nota: No hay nuevos modelos gratuitos descargables ni APIs gratis incluidas en este cambio; son controladores y núcleos de bajo nivel).*

## Avisos
- **Requisitos de hardware extremos:** Los cambios principales están diseñados para hardware empresarial muy costoso y específico: tarjetas con arquitectura SM120 (como 4 tarjetas RTX PRO 6000) o SM100/SM103 (Blackwell / GB200/GB300).
- **Incompatibilidad con GPUs comunes:** No funcionará ni aportará mejoras si intentas correr estas optimizaciones de DeepSeek en tarjetas de consumo general habituales (series RTX 3000 o 4000) ni en procesadores estándar (CPU).
- **Licencia:** Apache 2.0 (código abierto comercialmente usable).
- **Riesgo:** Si un usuario envía entradas con vectores o datos corruptos que causen valores infinitos, su petición será cancelada automáticamente con un mensaje de error.

## ¿Sirve para sus proyectos?
No.
- **Para conectores a APIs:** Innecesario. Si trabajas llamando a APIs externas (como OpenAI, Anthropic o modelos en la nube), toda la optimización interna del hardware la gestiona el proveedor del servicio.
- **Para proyectos personales con IA gratis o apps web sencillas:** TensorRT-LLM es una herramienta compleja pensada para centros de datos y clústeres de GPUs muy caras. Para correr modelos propios y gratuitos localmente en servidores pequeños o PCs comunes, existen alternativas mucho más accesibles y ligeras (como Ollama, vLLM o llama.cpp).
