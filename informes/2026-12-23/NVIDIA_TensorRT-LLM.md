# NVIDIA/TensorRT-LLM

_Se revisaron los cambios: 23 commits, 179 archivos._

EN UNA LÍNEA: TensorRT-LLM de NVIDIA optimiza y ejecuta modelos de lenguaje grandes en GPUs NVIDIA mediante una API de Python y runtimes de C++.

UTILIDAD: baja

## Qué es
- Es un repositorio de NVIDIA llamado TensorRT-LLM con 15,343 estrellas.
- Proporciona una API de Python para definir Modelos de Lenguaje Grandes (LLMs).
- Soporta optimizaciones para hacer inferencia eficiente en GPUs NVIDIA.
- Incluye componentes para crear runtimes de Python y C++ que orquestan la ejecución de inferencia.
- Que sea "fácil de usar" está afirmado en la descripción, pero no se demuestra en el material (sin confirmar).

## Qué cambió
- Se actualizó la carga de checkpoints con las opciones "native" y "rank_striped_read_ahead" para leer pesos más rápido.
- Se agregó soporte para decodificación especulativa con el drafter DFlash2 en Muse Spark Open.
- Se agregó soporte para prompt embeds en más modelos, entre ellos Qwen4-Exp y DeepSeek-V4.
- Se separó el servidor VisualGen (VisualGenServer) del servidor OpenAI (OpenAIServer).
- Se cambiaron las reglas de enrutamiento MoE (mezcla de expertos) con cubos de "media octava" y distribución automática.
- Se agregó un nuevo kernel de atención llamado H3DitAttnCute para MiniMax-H3 en GPUs Blackwell (SM100/SM103).
- Se actualizaron las reglas de sanciones de muestreo (repetition_penalty, presence_penalty, frequency_penalty) en decodificación especulativa.
- Se modificó el conector de caché KV (Mooncake) para cargas asíncronas y manejo de páginas faltantes.
- Se agregaron tests para modelos Qwen3-MoE, Qwen3-Next, Step3p.7 y T5.

## Cosas útiles
- API de Python para definir y ejecutar LLMs.
- Servidor con rutas compatibles con la API de OpenAI (/v1/completions, /v1/chat/completions, /v1/responses).
- Ejemplos de configuración para decodificación especulativa (por ejemplo, spec_dflash.yaml).
- Código reutilizable en C++ y Python para runtimes de inferencia y optimización de kernels en GPUs NVIDIA.

## Avisos
- Requiere GPUs NVIDIA; está optimizado específicamente para ellas y algunos kernels solo funcionan en Blackwell SM100/SM103.
- Algunos cambios están marcados como experimentales o prototipo.
- Hay cambios rotundos (BREAKING CHANGE), por ejemplo se eliminó la biblioteca flashinfer_trtllm_gen.
- Algunas configuraciones de lectura de checkpoints requieren suficiente memoria en el host.
- Que no funcione en hardware que no sea NVIDIA se infiere, pero el material no lo dice explícitamente (sin confirmar).
- Los detalles exactos de la licencia y los costos no se proporcionan en el material (sin confirmar).

## ¿Sirve para sus proyectos?
No. Está diseñado para inferencia de alto rendimiento en GPUs NVIDIA, lo que requiere hardware específico y no encaja bien con proyectos personales gratuitos, apps web simples ni automatizaciones básicas. Que pueda ser útil en algún caso de esos proyectos no se puede afirmar a partir del material (sin confirmar).

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
