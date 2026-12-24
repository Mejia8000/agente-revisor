# google-gemini/gemini-cli

_Se revisaron los cambios: 1 commits, 7 archivos._

EN UNA LÍNEA: El repositorio gemini-cli agregó controles de seguridad para evitar que su agente de terminal lea archivos fuera de la carpeta de trabajo sin pedir confirmación.

UTILIDAD: media

## Qué es
Hecho: gemini-cli es un agente de inteligencia artificial de código abierto que funciona en la terminal y usa los modelos de Google Gemini (según la descripción del repositorio).
Hecho: los archivos modificados tienen licencia Apache-2.0.
Suposición (sin confirmar): este cambio hace que la herramienta sea más segura para automatizaciones personales.

## Qué cambió
Hecho: el commit se llama "fix(core): prevent out-of-workspace shell file reads without confirmation (#31036)".
Hecho: se modificó el motor de políticas (policy-engine.ts) para analizar los comandos de shell de forma distinta en Windows y en otros sistemas.
Hecho: si el sistema no puede analizar un comando de shell, ahora pide confirmación al usuario (ASK_USER), excepto en modo YOLO.
Hecho: se agregaron pruebas para Windows que bloquean comandos que intentan leer archivos fuera del espacio de trabajo, incluso usando trucos como rutas con barras invertidas, variables de entorno, comillas especiales o comandos de PowerShell.
Hecho: se mejoró el análisis de comandos como grep, rg, find, sort y wc para evitar que escapen de la carpeta de trabajo mediante opciones o archivos de lista indirectos.
Suposición (sin confirmar): estos cambios detienen todos los intentos posibles de leer archivos ajenos al proyecto.

## Cosas útiles
Hecho: el código es de código abierto y gratuito (licencia Apache-2.0).
Hecho: se pueden reutilizar las funciones de validación de comandos (por ejemplo, tokenizeWindowsShellCommand y isKnownSafeCommand) en otros proyectos de Node.js que ejecuten comandos de terminal.
Suposición (sin confirmar): estas funciones sirven para proteger conectores a APIs o automatizaciones propias que ejecuten comandos de shell.

## Avisos
Hecho: es una herramienta de línea de comandos, no una API ni un modelo de IA listo para usar en apps web directamente.
Hecho: requiere Node.js y conocimiento de la terminal (se infiere por ser un CLI).
Suposición (sin confirmar): no hay costos asociados a este cambio en sí, pero usar Gemini puede tener costos según la API de Google (no confirmado en este material).
Suposición (sin confirmar): el modo YOLO desactiva las confirmaciones y puede ser riesgoso.

## ¿Sirve para sus proyectos?
Sí, si usan o planean usar gemini-cli en automatizaciones personales o conectores a APIs, porque este cambio evita que el agente lea archivos fuera de la carpeta de trabajo sin permiso. No, si solo desarrollan apps web y no usan la terminal ni Gemini CLI, porque este repositorio no ofrece modelos, APIs ni ejemplos para apps web directamente.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
