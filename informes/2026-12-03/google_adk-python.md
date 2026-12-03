# google/adk-python

_Se revisaron los cambios: 9 commits, 28 archivos._

EN UNA LÍNEA: Google lanzó actualizaciones de su herramienta gratuita de Python para crear y evaluar agentes de IA, con mejoras en la verificación de respuestas y en los clasificadores de decisiones.
UTILIDAD: alta

## Qué es
Hechos:
- Es un kit de herramientas de código abierto escrito en Python para crear, evaluar y desplegar agentes de IA con control y flexibilidad.
- El repositorio tiene más de 22 000 estrellas.
- Incluye ejemplos listos para usar, como bloquear herramientas riesgosas antes de ejecutarlas y enrutar mensajes de soporte a diferentes equipos.

Suposiciones:
- Ninguna.

## Qué cambió
Hechos:
- Se agregó GeminiDecisionsClassifier, que consulta la API de decisiones de Gemini (gemini-decision-1) en un solo paso y requiere GOOGLE_API_KEY o GEMINI_API_KEY.
- Los ejemplos de clasificador ahora usan GeminiDecisionsClassifier por defecto, aunque se puede cambiar por LlmClassifier u otro.
- GroundingPlugin ahora permite registrar hechos por sesión o por turno (FactScope.SESSION y FactScope.TURN), borrarlos y limpiarlos, en lugar de solo usar hechos fijos al iniciar.
- Se corrigieron errores en la evaluación de respuestas en tailandés, laos, jemés y birmano cuando incluyen dígitos.
- Se mejoró el reintento de escritura en BigQuery y la comparación de esquemas sin distinguir mayúsculas de minúsculas.
- Se corrigió el cierre de sesiones MCP cuando el usuario cancela la operación.
- Se agregaron muchas pruebas nuevas.

Suposiciones:
- Que GeminiDecisionsClassifier es más rápido que LlmClassifier para validar cada llamada a una herramienta (sin confirmar).

## Cosas útiles
Hechos:
- Ejemplo classifier_tool_gate: código para pedir confirmación al usuario antes de borrar datos o enviar correos.
- Ejemplo classifier_node: código para enrutar tickets de soporte a equipos según su contenido.
- GroundingPlugin: herramienta del kit para verificar que las respuestas del agente se basen en hechos registrados y agregar citas.
- Código de ejemplo para registrar hechos de políticas o inventario y usarlos en agentes.
- LlmClassifier sigue disponible para usar con cualquier modelo compatible con JSON.

Suposiciones:
- Que estos ejemplos se pueden copiar y adaptar sin costo adicional (sin confirmar).

## Avisos
Hechos:
- Algunas funciones están marcadas como experimentales y su interfaz puede cambiar entre versiones.
- GeminiDecisionsClassifier y CheckGroundingClient requieren una clave de API de Google (GOOGLE_API_KEY o GEMINI_API_KEY).
- El uso de BigQuery y otros servicios de Google Cloud puede generar costos.
- GroundingPlugin tiene límites: cantidad máxima de hechos y caracteres por hecho por revisión.
- La verificación de respuestas no revisa respuestas estructuradas (output_schema) ni respuestas que llaman a herramientas.
- Licencia: Apache 2.0 (visible en los archivos de código).

Suposiciones:
- Que los proyectos personales pueden usar las APIs de Google sin pagar (sin confirmar).

## ¿Sirve para sus proyectos?
Sí. Sirve para proyectos personales con IA gratis porque ofrece ejemplos de código para conectar APIs, validar llamadas a herramientas y verificar respuestas sin tener que escribir todo desde cero. También sirve para apps web y automatizaciones, aunque algunas funciones avanzadas requieren claves de API o servicios de Google Cloud que pueden tener costo.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
