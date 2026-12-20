# NVIDIA/TensorRT-LLM

_Se revisaron los cambios: 3 commits, 18 archivos._

EN UNA LÍNEA: Actualización en TensorRT-LLM que facilita configurar el nivel de razonamiento en el modelo Inkling 2 y optimiza monitoreos internos de memoria y pruebas.

UTILIDAD: Baja

## Qué es
TensorRT-LLM es un sistema de NVIDIA para ejecutar modelos de inteligencia artificial de texto (LLM) de forma muy rápida y eficiente usando tarjetas gráficas (GPU) de la marca NVIDIA.

## Qué cambió
* **Control de razonamiento en Inkling 2:** Ahora se puede usar directamente el campo estándar `reasoning_effort` (esfuerzo de razonamiento) en peticiones compatibles con OpenAI. Permite niveles como `none` (ninguno), `minimal`, `low`, `medium`, `high` y `max`. Si se envía una petición con formato de Anthropic con el pensamiento desactivado (`disabled`), el sistema lo convierte automáticamente en esfuerzo `none`.
* **Seguimiento de memoria:** El monitor de consumo de memoria de la tarjeta gráfica ahora identifica y etiqueta mejor bloques internos específicos de atención (DSA MQA y QSA PrimTS) y permite liberar memoria en caché cuando se resetean gráficos de CUDA.
* **Optimización en pruebas internas (CBTS):** Los sistemas internos de pruebas automatizadas del proyecto ahora evitan guardar archivos repetidos si los datos de cobertura no han cambiado.

## Cosas útiles
* **Ejemplo de petición HTTP:** Si se usa este servidor con el modelo Inkling 2, se puede controlar que no gaste tiempo pensando enviando `"reasoning_effort": "none"`:
```bash
curl http://localhost:8000/v1/chat/completions -H "Content-Type: application/json" -d '{
    "model": "thinkingmachines/Inkling-2-Small",
    "messages": [{"role": "user", "content": "Hola"}],
    "max_tokens": 1024,
    "reasoning_effort": "none"
}'
```
*(Nota: no se entregan APIs ni modelos gratis directamente en esta actualización).*

## Avisos
* **Requisitos:** Requiere computadoras o servidores con tarjetas gráficas dedicadas NVIDIA.
* **Límites de Inkling 2:** Solo admite texto (rechaza imágenes con error 400), no admite definir un límite fijo de tokens para pensar (`thinking_token_budget`) y, si se elige un esfuerzo de razonamiento alto con un `max_tokens` pequeño, el modelo puede gastar todo su espacio pensando y dejar la respuesta vacía.
* **Licencia:** Código bajo licencia de código abierto Apache-2.0.
* **Costos:** Aunque el software es gratuito, ejecutarlo requiere hardware costoso (tarjetas NVIDIA de gama alta, *sin confirmar* según el modelo exacto que se monte).

## ¿Sirve para sus proyectos?
No.
TensorRT-LLM está diseñado para personas o empresas que instalan y ejecutan modelos pesados en sus propios servidores con GPUs potentes de NVIDIA. Para proyectos personales basados en conectores a APIs gratuitas existentes, páginas web estándar o automatizaciones ligeras, esta herramienta agrega una complejidad innecesaria y no proporciona servicios de IA en la nube gratuitos listos para usar.
