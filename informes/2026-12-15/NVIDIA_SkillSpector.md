# NVIDIA/SkillSpector

_Se revisaron los cambios: 7 commits, 4 archivos._

EN UNA LÍNEA: SkillSpector es un escáner de seguridad de NVIDIA que revisa habilidades de agentes de IA antes de instalarlas para buscar programas maliciosos, robo de datos y otros riesgos.

UTILIDAD: media

## Qué es
Hechos:
- Es un repositorio llamado NVIDIA/SkillSpector.
- Es un escáner de seguridad para habilidades de agentes de IA.
- Detecta vulnerabilidades, patrones maliciosos, riesgos de seguridad, inyección de instrucciones al modelo, robo de datos y riesgos en la cadena de suministro.
- Funciona con habilidades de Claude Code, Codex y MCP.
- Tiene 29 772 estrellas en su repositorio.
Suposiciones:
- Que es gratuito o de código abierto: sin confirmar.
- Que lo mantiene directamente NVIDIA: sin confirmar.

## Qué cambió
Hechos:
- Se separó el tiempo de procesador (CPU) usado para cargar las reglas YARA del tiempo de espera del flujo de trabajo.
- Se mejoró el seguimiento de los identificadores de procesos (PID) de trabajos en segundo plano en scripts de shell.
- Se mantienen visibles los comandos de solo lectura para los enlaces de comandos del shell principal.
- Se inició el tiempo de espera del bloqueo de reglas YARA al momento de adquirirlo.
- Se corrigieron tiempos de espera agotados (timeouts) en la carga de reglas YARA.
- Se preservan los enlaces de comandos del shell principal entre trabajos en segundo plano.
- En el código de análisis de bash se agregaron funciones para detectar comandos en subshell, guardar PID de trabajos, detectar esperas de solo lectura y llevar un historial de reenvío.
- En el analizador YARA estático se agregó un límite de tiempo para el bloqueo de reglas y se ajustó el cálculo del tiempo restante.
- Se agregaron pruebas para cambios en listas (arrays) en segundo plano, comandos de espera y carga de reglas YARA sin fecha límite acumulada.

## Cosas útiles
Hechos:
- El material incluye ejemplos de código en las pruebas que muestran comandos bash considerados peligrosos o seguros (por ejemplo, uso de variables, comandos en segundo plano y espera de procesos).
- Es un escáner de seguridad especializado en habilidades de agentes de IA.
Suposiciones:
- Que esos ejemplos de código se pueden reutilizar en otros proyectos: sin confirmar.
- Que incluye modelos, APIs o herramientas gratis listas para usar: no se menciona en el material, sin confirmar.

## Avisos
Hechos:
- El material no menciona el costo ni la licencia de uso.
- El material no menciona requisitos de computadora ni de instalación.
- Según la descripción, se enfoca en Claude Code, Codex y MCP, no en cualquier app web.
Suposiciones:
- Que puede tener límites de uso o costos ocultos: sin confirmar.
- Que requiere conocimientos de programación para integrarlo: sin confirmar.
- Que puede no detectar todos los peligros o puede marcar como peligros algo que no lo es: sin confirmar.

## ¿Sirve para sus proyectos?
No, salvo que instalen habilidades de agentes de IA en Claude Code, Codex o MCP. El escáner está especializado en eso y el material no confirma que sea gratuito ni que sirva para apps web o automatizaciones genéricas.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
