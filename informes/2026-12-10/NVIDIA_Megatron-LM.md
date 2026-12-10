# NVIDIA/Megatron-LM

_Se revisaron los cambios: 18 commits, 300 archivos._

EN UNA LÍNEA: Actualización del motor de NVIDIA con aceleración para arquitectura Blackwell, ajustes en optimizadores avanzados, mejoras de seguridad y limpieza de código antiguo.
UTILIDAD: Baja

## Qué es
Es un sistema avanzado de NVIDIA en código abierto diseñado para entrenar y poner a funcionar modelos de inteligencia artificial gigantescos (como modelos de lenguaje tipo GPT) repartidos a lo largo de cientos o miles de tarjetas gráficas profesionales conectadas en red.

## Qué cambió
* **Aceleración con FlashInfer:** Se añadió compatibilidad con las herramientas FlashInfer y FlashAttention-4 para acelerar los cálculos de atención (DSA sobre GQA) durante la generación de texto en tarjetas gráficas modernas de arquitectura Blackwell (SM100).
* **Parche de seguridad:** En las pruebas de evaluación multimodal (MMMU), se reemplazó la función peligrosa `eval()` por `ast.literal_eval()`, lo que impide que archivos de datos manipulados puedan ejecutar comandos destructivos en la máquina.
* **Separación de optimizadores (Muon):** Ahora se puede configurar de forma independiente cómo optimizar las partes densas del modelo y las partes de expertos (MoE) mediante el nuevo parámetro `--muon-expert-tp-mode`.
* **Gráficos CUDA para evaluación:** Se agregó la opción `--cuda-graph-capture-eval` para acelerar los pasos de validación periódica durante el entrenamiento sin mezclar la memoria con las fases de aprendizaje.
* **Limpieza de funciones antiguas:** Se eliminaron scripts obsoletos (como `pretrain_mamba.py` y utilidades dentro de la carpeta `tasks/`), obligando a usar las nuevas versiones unificadas.
* **Reorganización interna:** Todo el sistema de conversión de modelos puente (Megatron Bridge) se agrupó en carpetas ordenadas por familias de modelos (DeepSeek, Qwen, Nemotron, Gemma, etc.).

## Cosas útiles
* **Ejemplo de seguridad en código:** El reemplazo de `eval()` por `ast.literal_eval(sample['options'])` en `examples/multimodal/evaluation/mmmu_utils.py` es un patrón de Python estándar y reutilizable si en tus proyectos necesitas leer listas o textos sin riesgo de ataques.
* **APIs o modelos gratis:** No incluye modelos preentrenados gratuitos ni APIs listas para consumir; es exclusivamente la infraestructura interna de entrenamiento.

## Avisos
* **Hardware inaccesible:** La mayor parte del código está optimizada para servidores industriales (NVIDIA H100 y Blackwell GB200/NVL72) con memoria de múltiples tarjetas en paralelo.
* **Dependencias estrictas:** Requiere entornos Linux con versiones muy específicas de CUDA, PyTorch y paquetes en fase preliminar como `flash-attn-4==4.0.0b34`.
* **Rotura de compatibilidad:** Quien utilizara scripts antiguos como `tasks/finetune_utils.py` verá fallar sus llamadas si actualiza el repositorio.
* **Licencia:** Apache 2.0 (software libre para uso y modificación).

## ¿Sirve para sus proyectos?
No. Esta herramienta está pensada para centros de datos masivos y empresas que entrenan modelos desde cero con presupuestos elevados (sin confirmar: intentar usarlo en la nube costaría miles de dólares). Para proyectos personales con APIs gratuitas, aplicaciones web o automatizaciones, herramientas ligeras como LangChain, LiteLLM, Ollama o simples llamadas HTTP a proveedores en la nube son las opciones adecuadas.
