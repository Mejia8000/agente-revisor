# google/elephant-goldfish-model

_Se revisaron los cambios: 2 commits, 8 archivos._

EN UNA LÍNEA: Se unificó la validación de plantillas de propuestas de cambio (Pull Requests) en GitHub Actions y se separaron las métricas de aislamiento en las pruebas.

UTILIDAD: Baja

## Qué es
Es un repositorio de código abierto de Google (`google/elephant-goldfish-model`) enfocado en ser un complemento (plugin) para diseñar y revisar software utilizando agentes de inteligencia artificial.

## Qué cambió
*   **Validación compartida de plantillas:** Se creó un nuevo script en Python (`.github/scripts/pr_template.py`) que centraliza las reglas para comprobar que las descripciones de los Pull Requests cumplan con el formato requerido (secciones obligatorias, tipo de contribución y verificación humana).
*   **Ajustes en GitHub Actions:** El flujo de trabajo (`pr-scope-advisory.yml`) y el script de triaje (`review_pr.py`) ahora reutilizan este nuevo script para no duplicar código y evitar evaluar código no confiable.
*   **Separación en la tabla de pruebas:** En la documentación (`TESTING.md` y `docs/harnesses.md`), se dividió la evaluación de aislamiento de los entornos de prueba en dos columnas: el aislamiento de la conversación original (*Parent-turn isolation*) y la exclusión de archivos de instrucciones del sistema (*Instruction-file exclusion*).
*   **Pruebas internas:** Se actualizaron los archivos de prueba para validar que estas reglas funcionen correctamente.

## Cosas útiles
*   **Código reutilizable:** El archivo `.github/scripts/pr_template.py` ofrece un ejemplo claro y funcional en Python (usando solo librerías estándar: `dataclasses`, `re`, `json`) para validar textos y casillas de verificación en Markdown usando expresiones regulares.
*   **Modelos/APIs:** El archivo modificado `review_pr.py` hace referencia interna al modelo `gemini-4-argon` (sin confirmar su disponibilidad o gratuidad para uso general).

## Avisos
*   **Licencia:** Apache 2.0 (software libre de uso comercial y modificación, respetando los avisos de derechos de autor).
*   **Requisitos:** Requiere Python 3 para ejecutar el validador y Node.js si se quieren correr las pruebas de los flujos de GitHub.
*   **Riesgos y límites:** No hay riesgos directos de seguridad añadidos; el cambio busca prevenir la ejecución de código no confiable durante la revisión automática. Costos o límites de las APIs asociadas: sin confirmar en estos cambios.

## ¿Sirve para sus proyectos?
No. Los cambios corresponden a tareas de mantenimiento interno del repositorio (flujos de trabajo de GitHub Actions, validación de formatos de texto para contribuciones y registros de documentación). No incluye conectores funcionales de APIs, modelos locales ni componentes listos para usar en tus aplicaciones web o automatizaciones.
