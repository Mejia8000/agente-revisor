# NVIDIA/SkillSpector

_Se revisaron los cambios: 4 commits, 4 archivos._

EN UNA LÍNEA: SkillSpector es un escáner de seguridad de NVIDIA que revisa habilidades de agentes de IA antes de instalarlas.

UTILIDAD: media

## Qué es
Hechos:
- Es un repositorio público de NVIDIA en GitHub con 29.899 estrellas.
- Es un escáner de seguridad para habilidades (skills) de agentes de IA.
- Detecta vulnerabilidades, patrones maliciosos, riesgos de seguridad, inyección de prompts, extracción de datos y riesgos de la cadena de suministro.
- Está diseñado para habilidades de Claude Code, Codex y MCP.
- Se usa antes de instalar esas habilidades.

Suposiciones:
- Es gratuito (sin confirmar).
- Es de código abierto (sin confirmar).

## Qué cambió
Hechos:
- Se agregó una plantilla para reportar errores o resultados incorrectos (falsos positivos) del escáner.
- Se agregó una opción para reportar problemas de seguridad de forma privada a NVIDIA.
- Se modificó el código de la puerta de enlace OpenAI para que también funcione con el modelo "aws/anthropic/bedrock-claude-sonnet-5".
- Se agregaron pruebas automáticas para ese modelo de Bedrock.
- Se corrigió cómo se pide la salida con nombre de herramienta para Bedrock Sonnet 5.

Suposiciones:
- Estos cambios evitan errores al leer respuestas de los modelos de IA (sin confirmar).
- La plantilla de reporte ayuda a encontrar fallos más rápido (sin confirmar).

## Cosas útiles
Hechos:
- Plantilla de reporte de bugs y falsos positivos en .github/ISSUE_TEMPLATE/bug_or_false_positive.md.
- Código de prueba en tests/unit/test_structured_response.py que muestra cómo conectar con modelos vía puerta de enlace OpenAI y validar respuestas estructuradas.
- Función _gateway_output_preference en src/skillspector/llm_utils.py para configurar la salida de modelos compatibles con OpenAI.

Suposiciones:
- Ese código se puede reutilizar en otros proyectos sin cambios grandes (sin confirmar).

## Avisos
Hechos:
- El material no menciona el costo, la licencia ni los requisitos de instalación.
- El escáner se enfoca en habilidades de Claude Code, Codex y MCP, no en cualquier programa de IA.
- Para reportar vulnerabilidades de seguridad se debe usar un canal privado de NVIDIA, no el formulario público de errores.

Suposiciones:
- Puede requerir claves de API o cuentas de NVIDIA para funcionar con ciertos modelos (sin confirmar).
- Puede tener límites de uso o costos ocultos (sin confirmar).

## ¿Sirve para sus proyectos?
Sí, solo si usan o planean instalar habilidades de Claude Code, Codex o MCP, porque entonces pueden revisarlas en busca de riesgos de seguridad antes de usarlas. Si sus proyectos personales son solo conectores a APIs, modelos propios, apps web o automatizaciones sin esas habilidades específicas, la utilidad es limitada.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
