# NVIDIA/SkillSpector

_Se revisaron los cambios: 12 commits, 31 archivos._

EN UNA LÍNEA: SkillSpector es un escáner de seguridad que revisa habilidades de agentes de IA antes de instalarlas para detectar vulnerabilidades y riesgos.

UTILIDAD: alta

## Qué es
Hechos:
- Es un repositorio de NVIDIA en GitHub llamado SkillSpector.
- Es un escáner de seguridad para habilidades de agentes de IA (Claude Code, Codex y habilidades MCP).
- Detecta vulnerabilidades, patrones maliciosos, inyección de prompts, exfiltración de datos y riesgos de la cadena de suministro.
- Tiene 28,165 estrellas en GitHub.
- Puede ejecutarse con Docker sin instalar Python.
- Los archivos de prueba nuevos indican licencia Apache-2.0.

Suposiciones:
- Es de uso gratuito (sin confirmar explícitamente en la descripción proporcionada).

## Qué cambió
Hechos:
- Se corrigieron errores en el escaneo de dependencias npm, resolución de artefactos instalados, detección de tokens de sesión y banderas de Docker.
- Se agregó detección de configuraciones de sandbox desactivadas (BH3).
- Se agregó detección de envío de datos con clientes HTTP de Ruby y Go (patrón E1).
- Los archivos .whl de Python ahora se tratan como contenedores ZIP esperados.
- Se agregó la opción --report para generar varios reportes adicionales (JSON, Markdown, SARIF, terminal) a partir de un mismo escaneo.
- Se agregó validación para que el número de workers en batch scan sea un número positivo.
- Se mejoró la guía del skill-inspector para revisar el artefacto exacto que se instalará, no la rama predeterminada del repositorio.
- Se agregó manejo de errores para módulos nativos bloqueados por Windows Application Control (WDAC), con workarounds como usar WSL o Docker.
- Se actualizaron dependencias con parches de seguridad (pyasn1, cryptography, pyjwt, langgraph).
- Se agregaron pruebas automatizadas para las nuevas funciones.

Suposiciones:
- Que estos cambios pertenecen a una versión 2.12.0 aún no publicada (sin confirmar si ya se lanzó como versión oficial).

## Cosas útiles
- Código disponible bajo licencia Apache-2.0 (según archivos de prueba nuevos).
- Imagen de Docker para ejecutar el escáner sin instalar Python.
- Ejemplos de comandos para escanear carpetas y generar reportes en varios formatos.
- Opción --report para crear reportes adicionales sin volver a escanear.
- Escaneo recursivo de colecciones de habilidades.
- Batch scan para analizar múltiples habilidades a la vez.
- Reportes en formato SARIF, usados por herramientas de seguridad.
- Código de ejemplo para integrar escaneos en scripts y automatizaciones.

## Avisos
Hechos:
- La imagen oficial de Docker está basada en Python 3.12-slim-bookworm.
- En Windows con Windows Application Control (WDAC), el escáner no inicia si se bloquean módulos nativos sin firmar (por ejemplo, ormsgpack y yara-python). Los workarounds son usar WSL, la imagen de Docker o pedir al administrador que permita el directorio de instalación.
- Algunos análisis pueden requerir claves de API de LLM (costo no especificado).
- Los escaneos tienen límites de tiempo (90 segundos de escaneo, más hasta 90 segundos de inicio).
- Los reportes adicionales no vuelven a ejecutar los analizadores ni cambian los límites del escaneo.
- Según la guía del skill-inspector, no se deben ejecutar scripts de instalador del objetivo durante la revisión.
- La licencia Apache-2.0 solo se confirma en los archivos de prueba nuevos, no en todo el repositorio según el material proporcionado (sin confirmar para el proyecto completo).

Suposiciones:
- Que es útil en todos los sistemas operativos excepto la limitación de WDAC en Windows (sin confirmar).

## ¿Sirve para sus proyectos?
Sí. Sirve para proyectos personales con IA gratis, apps web y automatizaciones porque permite revisar habilidades de agentes de IA (como conectores a APIs o modelos propios) antes de instalarlas, buscando riesgos de seguridad, exfiltración de datos o inyección de prompts. Genera reportes en formatos útiles (JSON, SARIF, Markdown) y se puede ejecutar con Docker sin instalar Python. Si se usa en Windows con WDAC activo, puede requerir usar WSL o Docker.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
