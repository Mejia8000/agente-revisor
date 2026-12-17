# google/elephant-goldfish-model

_Se revisaron los cambios: 2 commits, 5 archivos._

EN UNA LÍNEA: Mejoras internas en las pruebas para validar enlaces de documentación y un ajuste estricto al verificar identificadores de espacios de trabajo.

UTILIDAD: Baja

## Qué es
Es un complemento (*plugin*) de código abierto de Google diseñado para ayudar a planificar, diseñar y revisar software mediante agentes de inteligencia artificial.

## Qué cambió
* **Validación de documentación:** Se añadieron y mejoraron comprobaciones automáticas (en JavaScript y Python) para evitar enlaces rotos en la documentación y asegurar que los comandos explicados coincidan exactamente con las funciones (*skills*) existentes.
* **Metadatos visuales:** Se vinculó un icono oficial (`assets/icon.svg`) en la configuración de la habilidad principal (`skills/egm/SKILL.md`).
* **Verificación más estricta en evaluaciones:** En la herramienta de pruebas con agentes (`runner.py`), ahora se exige que el identificador del espacio de trabajo venga únicamente bajo la clave `"id"` y en formato de texto; ya no se acepta la alternativa anterior (`"workspace_id"`).

## Cosas útiles
* **Ejemplo de código para revisar enlaces:** El script `site/scripts/check-docs.mjs` contiene una función útil para recorrer carpetas y verificar que los enlaces dentro de archivos Markdown no apunten a páginas inexistentes.
* **Ejemplo de pruebas en Python:** El archivo `tests/unit/test_documentation_sync.py` muestra cómo usar expresiones regulares para comprobar que los textos de ayuda no mencionen comandos inexistentes.
*(Nota: No se incluyen modelos de IA gratis ni conectores nuevos a APIs en estos cambios).*

## Avisos
* **Licencia:** Apache-2.0 (código abierto permisivo).
* **Requisitos:** Requiere entornos de Python y Node.js si se quieren ejecutar las herramientas y sus pruebas.
* **Riesgo de compatibilidad:** Si utilizabas sus herramientas de evaluación interna de agentes, cualquier respuesta que entregue `"workspace_id"` en lugar de `"id"` ahora provocará un error intencional.
* **Costos:** El código es gratuito, pero el uso real con servicios de agentes externos podría implicar costos de plataformas en la nube (sin confirmar).

## ¿Sirve para sus proyectos?
**No.** Esta actualización solo contiene mantenimiento interno, pruebas de documentación y ajustes a herramientas internas de evaluación de Google. No aporta modelos gratuitos, conectores de APIs listos para usar ni funciones prácticas directas para tus aplicaciones web o automatizaciones personales.
