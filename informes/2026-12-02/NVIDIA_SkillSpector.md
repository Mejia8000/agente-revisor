# NVIDIA/SkillSpector

_Se revisaron los cambios: 2 commits, 6 archivos._

EN UNA LÍNEA: SkillSpector es un escáner de seguridad de NVIDIA que revisa habilidades de agentes de IA antes de instalarlas.
UTILIDAD: media

## Qué es
Hechos:
- Es un repositorio de NVIDIA llamado SkillSpector.
- Es un escáner de seguridad para habilidades de agentes de IA.
- Detecta vulnerabilidades, patrones maliciosos, inyección de prompts, envío oculto de datos y riesgos de la cadena de suministro.
- Trabaja con habilidades de Claude Code, Codex y MCP.
- Tiene 28,490 estrellas en su repositorio.

Suposiciones (sin confirmar):
- Que NVIDIA lo mantiene activamente.
- Que se puede usar sin costo.

## Qué cambió
Hechos:
- Ahora inspecciona archivos Python zipapp (.pyz y .pyzw), con o sin shebang de Python.
- Reconoce ejemplos de cercas de Markdown sin ocultar comandos sin resolver en el código vecino.
- Reporta configuraciones `sandbox` que desactivan el aislamiento o ejecutan comandos fuera de él.
- Reporta envíos de datos externos hechos con clientes HTTP de Ruby y Go; no reporta peticiones de solo lectura (`get`).
- Deja de marcar como dependencias sin fijar los rangos dentro de `package-lock.json` y `npm-shrinkwrap.json`.
- Se agregaron pruebas para zipapps de Python y sintaxis de Markdown.

Suposiciones (sin confirmar):
- Que estos cambios ya están disponibles en la versión 2.12.0, que aparece como "no publicada".

## Cosas útiles
Hechos:
- Código de prueba que muestra cómo detectar archivos zipapp y cercas de Markdown.
- Soporte para formatos .pyz, .pyzw, .zip, .whl y otros archivos comprimidos.

Suposiciones (sin confirmar):
- Que se puede reutilizar el código de los tests en otros proyectos.
- Que existe una herramienta de línea de comandos o API gratuita.

## Avisos
Hechos:
- La versión 2.12.0 está marcada como "Unreleased" (aún no publicada).
- El escáner se enfoca en habilidades de agentes de IA, no en cualquier aplicación web.

Suposiciones (sin confirmar):
- Que no tiene costo de licencia.
- Que requiere conocimientos técnicos para instalarlo y usarlo.

## ¿Sirve para sus proyectos?
No. Está diseñado para revisar habilidades de Claude Code, Codex y MCP antes de instalarlas. Si sus proyectos personales no usan esas habilidades, no le servirá para apps web, conectores a APIs o automatizaciones generales.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
