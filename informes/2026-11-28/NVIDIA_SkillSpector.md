# NVIDIA/SkillSpector

_Se revisaron los cambios: 1 commits, 3 archivos._

EN UNA LÍNEA: SkillSpector es una herramienta de NVIDIA que busca riesgos de seguridad en habilidades de agentes de IA antes de instalarlas.
UTILIDAD: baja

## Qué es
Hechos:
- Es un escáner de seguridad creado por NVIDIA.
- Analiza habilidades de agentes de IA, como las de Claude Code, Codex y MCP.
- Detecta vulnerabilidades, patrones maliciosos, inyección de instrucciones, robo de datos y riesgos en la cadena de suministro.
- Tiene 28,037 estrellas en su repositorio.
Suposiciones:
- Es una herramienta gratuita (sin confirmar).
- Es de código abierto (sin confirmar).

## Qué cambió
Hechos:
- Se corrigió el analizador para manejar rutas de carpetas entre comillas en comandos de Windows (archivos .bat y .cmd), por ejemplo `if exist "ruta\"`.
- Se agregó un tipo de origen llamado `_BatchParserSource` para archivos batch.
- Se agregó una expresión regular para detectar el patrón `CMD IF EXIST` con rutas entre comillas.
- Se actualizó `static_runner.py` para clasificar archivos `.bat` y `.cmd` como tipo "batch".
- Se agregaron pruebas automatizadas para estos casos de Windows batch.
Suposiciones:
- El cambio corrige un fallo que podía hacer que la herramienta ignorara riesgos en scripts de Windows (sin confirmar).

## Cosas útiles
Hechos:
- El código fuente está disponible en el repositorio.
- Hay ejemplos de pruebas en `tests/nodes/analyzers/test_cmd_if_exist_quoting.py`.
- El archivo de prueba nuevo indica licencia Apache-2.0.
Suposiciones:
- Se puede reutilizar este código en otros proyectos (sin confirmar).
- Hay modelos o APIs gratis relacionados con esta herramienta (sin confirmar; el material no los menciona).

## Avisos
Hechos:
- La licencia visible en el archivo de prueba es Apache-2.0.
- El cambio reciente solo aplica a archivos de Windows batch (.bat y .cmd).
Suposiciones:
- Puede requerir conocimientos avanzados de programación para usarlo o integrarlo (sin confirmar).
- Puede tener límites o costos que no se muestran en este material (sin confirmar).

## ¿Sirve para sus proyectos?
No. Esta herramienta está hecha para revisar habilidades de agentes de IA específicos (como Claude Code, Codex y MCP) antes de instalarlos. No está diseñada para revisar apps web, automatizaciones generales ni conectores a APIs propios.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
