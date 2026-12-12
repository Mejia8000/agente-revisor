# NVIDIA/SkillSpector

_Se revisaron los cambios: 7 commits, 7 archivos._

EN UNA LÍNEA: Se corrigió un fallo de seguridad en la extensión para agentes "Pi" para evitar que los reportes se guarden fuera del área de trabajo autorizada.

UTILIDAD: Baja

## Qué es
SkillSpector es una herramienta de NVIDIA para escanear la seguridad de las "habilidades" (skills o complementos) de agentes de IA (como MCP, Claude Code o Codex). Busca riesgos como robo de información, inyecciones de instrucciones maliciosas y vulnerabilidades antes de instalarlas.

## Qué cambió
* Se añadió un comando interno (`publish-report`) a la herramienta de terminal para guardar los informes de forma segura.
* La extensión para el agente "Pi" ahora comprueba la identidad exacta del disco y de la carpeta (usando identificadores del sistema llamados `device` e `inode`).
* Con esto se evita que un proceso malicioso cambie la carpeta mientras se hace el análisis para obligar al programa a escribir archivos en lugares no permitidos del equipo.
* Se añadieron pruebas automáticas y avisos en la documentación indicando que la herramienta y la extensión deben actualizarse a la vez.

## Cosas útiles
* La herramienta general permite revisar la seguridad de complementos de IA y soporta conexiones con proveedores como OpenAI, Anthropic, Gemini o NVIDIA (la disponibilidad de niveles gratuitos depende de cada proveedor, sin confirmar).
* En estos cambios concretos no hay modelos, APIs gratis ni fragmentos de código listos para reutilizar en otros proyectos.

## Avisos
* **Compatibilidad:** La escritura segura de archivos con estas restricciones está pensada para sistemas tipo POSIX (Linux/macOS); en otros entornos o plataformas sin soporte se recomienda no usar la opción de guardar archivos.
* **Requisitos:** Requiere Python, Node.js (versión 22 o superior según las pruebas) y el gestor `uv`.
* **Desfase de versiones:** Si actualizas la extensión de Pi pero usas una versión antigua del programa por línea de comandos, dará error al intentar guardar el reporte.
* **Licencia y costes:** Es un proyecto de código abierto publicado por NVIDIA (licencia exacta no detallada en este cambio, sin confirmar).

## ¿Sirve para sus proyectos?
No. Sus proyectos son aplicaciones web, automatizaciones y conectores de IA propios o gratuitos. Este cambio solo soluciona un problema técnico interno de seguridad al guardar archivos de texto dentro de una integración específica (el agente "Pi"), por lo que no aporta funciones ni código aprovechable para lo que usted construye.
