# NVIDIA/SkillSpector

_Se revisaron los cambios: 245 commits, 33 archivos._

EN UNA LÍNEA: SkillSpector es un escáner de seguridad de NVIDIA que revisa skills de agentes de IA (Claude Code, Codex y MCP) antes de instalarlos.

UTILIDAD: media

## Qué es
Hechos:
- Es un escáner de seguridad para skills de agentes de IA.
- Detecta vulnerabilidades, patrones maliciosos, inyección de prompts, extracción de datos y riesgos de la cadena de suministro.
- Funciona con skills de Claude Code, Codex y MCP.
- Está desarrollado por NVIDIA y forma parte del pipeline NVIDIA Verified Skills.
- Tiene 29,940 estrellas en el repositorio.
- Puede escanear carpetas, archivos SKILL.md, repositorios Git y archivos zip.
- Tiene modo estático (sin modelo de IA) y modo semántico (con modelo de IA configurado).
- Genera reportes en JSON, Markdown y SARIF.
- Tiene un servidor MCP para usar como herramienta dentro de sesiones de agentes.

Suposición: sin confirmar que es gratuito para todos los usos.

## Qué cambió
Hechos:
- 245 commits desde la última revisión, con muchos merges de ramas y solicitudes de extracción.
- Cambio en permisos de OpenCode: no guarda aprobaciones "always" para rutas, URLs o binarios con caracteres comodín literales (*, ?, \ fuera de Windows).
- Nueva regla para archivos GIF/PDF con texto legible que supera el límite de inspección: el veredicto pasa de SAFE a CAUTION.
- Mejora en el rendimiento de reglas estáticas P2, P5 y TM1 (ahora coinciden en tiempo lineal).
- Nuevo archivo CODE_OF_CONDUCT.md (Contributor Covenant 3.0).
- Cambios en la guía de contribución (CONTRIBUTING.md), incluyendo una ruta de borrador (draft PR) si no se pueden ejecutar pruebas de integración.
- Cambios en la instalación: recomienda Python 3.12 o 3.13, uv o pip, y opciones con o sin soporte MCP.
- Nuevo modo de escaneo: solo estático con --no-llm, o estático y semántico por defecto.
- Cambios en el escáner TP4: considera el contexto del flujo de trabajo del agente, no solo el código.
- Nuevas pruebas y límites de recursos para análisis de documentos y cadenas de Python.

Suposición: sin confirmar que todos estos cambios están publicados en una versión estable (el changelog dice "Unreleased").

## Cosas útiles
(modelos, APIs o herramientas gratis, ejemplos de código que se puedan reutilizar)
Hechos:
- Repositorio público y código de ejemplo para instalar y escanear.
- Ejemplo de comando: `skillspector scan ./mi-skill/ --no-llm`.
- Ejemplo de reporte JSON: `skillspector scan ./mi-skill/ --no-llm --format json --output reporte.json`.
- Ejemplo de script en Python para usar como gate de instalación antes de permitir una skill.
- Servidor MCP: `skillspector mcp` o con HTTP en `127.0.0.1:8000`.
- Soporte para Docker sin instalar Python.
- Código de ejemplo para crear analizadores estáticos propios.

Suposición: sin confirmar que los ejemplos funcionan sin cambios en cualquier sistema operativo.

## Avisos
(requisitos, licencia, costos, límites, riesgos)
Hechos:
- Requiere Python 3.12 o 3.13 para instalación con ruedas precompiladas de YARA.
- El análisis semántico envía contenidos de archivos al proveedor de LLM configurado.
- El análisis de cadena de suministro envía nombres y versiones de dependencias a OSV.dev por defecto.
- No ejecuta la skill escaneada, pero no es un sandbox: no aísla una skill si decides instalarla.
- Algunos análisis pueden quedar incompletos por límites de tiempo o tamaño; el CLI puede salir con código 1 o 2.
- Hay un Código de Conducta para contribuir al proyecto.
- Las vulnerabilidades de seguridad se deben reportar de forma privada a NVIDIA PSIRT, no por GitHub issues.

Suposición: sin confirmar la licencia de uso y si hay costos asociados (el material no muestra un archivo LICENSE ni precios).

## ¿Sirve para sus proyectos?
(sus proyectos: proyectos personales con IA gratis (conectores a APIs, modelos propios), apps web y automatizaciones). Di sí o no y por qué.

Sí, si instalan skills de agentes de terceros (MCP, Claude Code o Codex) en sus automatizaciones; incluye un modo estático gratuito que no requiere credenciales de IA. No es un escáner general para código de apps web propias ni para conectores API que no estén empaquetados como skills.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
