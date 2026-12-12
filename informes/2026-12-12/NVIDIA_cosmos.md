# NVIDIA/cosmos

_Se revisaron los cambios: 7 commits, 300 archivos._

EN UNA LÍNEA: NVIDIA migra habilidades de inferencia para agentes, añade recetas de evaluación de modelos de física y un índice de herramientas de desarrollo.

UTILIDAD: baja

## Qué es
NVIDIA Cosmos es una plataforma de modelos fundacionales de "IA física" y modelos de mundo, pensada para generar vídeo con física realista y controlar robots o vehículos autónomos.

## Qué cambió
- **Habilidades para agentes:** Se integraron enlaces simbólicos en `.agents/` y `.claude/` para que asistentes de código (como Claude Code o Codex) ejecuten tareas de inferencia (generación de medios, razonamiento, simulación y acción robótica).
- **Recetas de evaluación técnica:** Se añadieron scripts, parches y cuadernos interactivos (Jupyter) para evaluar calidad en pruebas estándar de física y vídeo (`PAI-Bench-C`, `PAI-Bench-G`, `PhysicsIQ` y `RBench`).
- **Verificación de enlaces:** Se creó un script en Python (`check_hf_model_card_links.py`) y un flujo de trabajo para detectar automáticamente enlaces rotos entre GitHub y las fichas de modelos en Hugging Face.
- **Índice de desarrollo:** Se añadió `DEVELOPER_INDEX.md`, un directorio con enlaces a 36 proyectos y conjuntos de datos de NVIDIA para entrenar, acelerar y desplegar modelos de mundo.

## Cosas útiles
- **Script validador de enlaces (`.github/scripts/check_hf_model_card_links.py`):** Utiliza únicamente la biblioteca estándar de Python (sin instalar librerías adicionales). Sirve como ejemplo reutilizable para revisar enlaces web, anclas de Markdown y APIs de Hugging Face en cualquier proyecto.
- **Cuadernos de evaluación:** En `evaluation/cosmos3/` hay cuadernos (`.ipynb`) que muestran cómo configurar inferencia de vídeo y medición de métricas con PyTorch.

## Avisos
- **Requisitos de hardware extremos:** Ejecutar estos modelos o sus pruebas de rendimiento requiere infraestructura pesada (habitualmente de 4 a 8 GPUs de centro de datos como H100 o B200).
- **Descargas masivas:** Los pesos de los modelos superan con facilidad las decenas de gigabytes (por ejemplo, ~90 GB en variantes grandes).
- **Acceso restringido:** Muchos modelos y conjuntos de datos en Hugging Face son cerrados ("gated") y exigen aprobación de NVIDIA y una clave `HF_TOKEN`.
- **Licencias mixtas:** Aunque parte del código usa la licencia OpenMDW de NVIDIA, varias herramientas y datasets asociados tienen restricciones para uso exclusivamente no comercial.

## ¿Sirve para sus proyectos?
No. Sus modelos y herramientas están orientados a simulación física pesada y robótica en entornos con múltiples GPUs de servidor. Para proyectos personales con APIs gratuitas, desarrollo web y automatizaciones convencionales, Cosmos resulta inviable por sus requisitos de cómputo y complejidad.
