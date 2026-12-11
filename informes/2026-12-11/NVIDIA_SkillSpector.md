# NVIDIA/SkillSpector

_Se revisaron los cambios: 1 commits, 4 archivos._

EN UNA LÍNEA: Herramienta de seguridad que analiza complementos de agentes de inteligencia artificial para detectar código malicioso antes de instalarlos.

UTILIDAD: Baja

## Qué es
Es un programa de seguridad desarrollado por NVIDIA para revisar "habilidades" o complementos de agentes de inteligencia artificial (como extensiones para Claude Code, Codex o servidores MCP). Su objetivo es encontrar problemas antes de que el usuario los instale, tales como manipulación maliciosa de instrucciones (*prompt injection*), robo de datos o comandos peligrosos.

## Qué cambió
En esta actualización técnica se corrigieron dos detalles de análisis:
1. **Archivos de Python sin extensión:** Ahora el escáner reconoce correctamente los programas escritos en Python aunque no terminen en `.py` (por ejemplo, scripts ejecutables que usan una cabecera para ejecutarse con herramientas como `uv`).
2. **Ejemplos en documentación (Markdown):** Se mejoraron las reglas para que no confunda fragmentos de texto explicativo (como tablas comparativas de formato o ejemplos de respuestas HTTP) con código ejecutable real.

## Cosas útiles
- **Código reutilizable:** Incluye expresiones regulares y lógica en Python para distinguir cuándo un bloque de texto en formato Markdown es solo documentación explicativa y cuándo podría ser un comando ejecutable.
- **Sin modelos ni APIs gratis:** Este repositorio no regala acceso a modelos de lenguaje ni a servidores de IA externos.

## Avisos
- **Requisitos:** Funciona con el lenguaje de programación Python.
- **Licencia y costos:** No se detallan en este cambio la licencia específica ni posibles costos adicionales (sin confirmar).
- **Límites:** Es únicamente una herramienta de análisis y reporte; no corrige los errores en el código por sí sola ni crea agentes de IA.

## ¿Sirve para sus proyectos?
**No.** No le sirve para construir sus aplicaciones web, automatizaciones ni para conectar modelos de IA. 

Solo le tendría alguna utilidad indirecta si en el futuro usted decide descargar e instalar complementos o herramientas de terceros (servidores MCP o habilidades de agentes) en sus flujos de trabajo y desea analizarlos previamente para asegurarse de que no tengan virus o trampas. Para la creación directa de sus proyectos, no aporta componentes funcionales.
