# google/elephant-goldfish-model

_Se revisaron los cambios: 3 commits, 11 archivos._

EN UNA LÍNEA: Actualización interna centrada en asegurar dependencias de publicación, ignorar archivos temporales de Claude Code y validar que la web coincida con las instrucciones de los agentes.

UTILIDAD: Baja

## Qué es
Es un complemento (plugin) de código abierto para diseñar y revisar código o software utilizando agentes de inteligencia artificial.

## Qué cambió
- **Validación de documentación:** Se añadieron pruebas automáticas (`test_site_skill_pages.py`) para revisar que las páginas web del proyecto coincidan con las instrucciones reales de cada habilidad (`SKILL.md`), verificando nombres de comandos y nombres de archivos generados.
- **Nombres de reportes explícitos:** Se detallaron los nombres de los reportes en la documentación (por ejemplo, `{YYYY-MM-DD}_DRIFT_REPORT.md` y `consolidated_review_report.md`).
- **Omisión de carpetas de Claude Code:** Los scripts que revisan y escanean el repositorio ahora ignoran la carpeta `.claude` para no analizar copias de trabajo temporales.
- **Seguridad en dependencias:** El proceso de publicación (`release.yml`) ahora instala paquetes de Python exigiendo la comprobación de huellas digitales de seguridad (`--require-hashes`), evitando la instalación de librerías manipuladas.

## Cosas útiles
- **Ejemplo de prueba para documentación:** El archivo `tests/unit/test_site_skill_pages.py` sirve como ejemplo reutilizable en Python para verificar automáticamente que los textos de ayuda o páginas web no queden desalineados con respecto al código.
- **Comando seguro de instalación:** El uso de `python -m pip install --require-hashes --only-binary=:all: -r requirements/ci-test.txt` muestra cómo bloquear dependencias por seguridad en scripts de automatización.
- *(Nota: Este cambio no incluye modelos propios descargables ni APIs gratuitas listas para usar).*

## Avisos
- **Licencia:** Apache 2.0 (código abierto permisivo de Google).
- **Requisitos:** Utiliza Python (versión 3.12 según sus archivos de flujo) y librerías como `pytest` y `pyyaml`.
- **Costos y consumo:** El proyecto aclara en sus textos que utiliza varios agentes a la vez, por lo que consume más cuota de uso de modelos de IA que una consulta normal (el proveedor de IA específico o costo exacto queda *sin confirmar* según las credenciales que configure el usuario).

## ¿Sirve para sus proyectos?
No.
**Por qué:** Este proyecto está diseñado específicamente para asistir en el diseño y revisión de arquitectura de software mediante múltiples agentes, y esta actualización solo incluye mantenimiento interno (pruebas y seguridad de CI). No ofrece conectores listos para APIs gratuitas, plantillas para apps web ni modelos propios, y su arquitectura multiagente tiende a agotar con rapidez los límites de uso de las cuentas gratuitas de IA.
