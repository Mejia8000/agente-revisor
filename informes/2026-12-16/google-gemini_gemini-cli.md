# google-gemini/gemini-cli

_Se revisaron los cambios: 3 commits, 12 archivos._

EN UNA LÍNEA: Agente de inteligencia artificial oficial de Google para interactuar con Gemini directamente desde la terminal del sistema.

UTILIDAD: Media

## Qué es
Es una herramienta de línea de comandos (CLI) de código abierto que permite usar los modelos de Gemini en la terminal. Sirve para automatizar tareas, interactuar con el código de tus proyectos, ejecutar herramientas externas mediante protocolos abiertos (como MCP) y correr procesos dentro de entornos aislados (contenedores).

## Qué cambió
En las versiones recientes (v0.74.0 y vista previa v0.75.0):
- **Búsqueda web controlada:** Se agregó un límite de tiempo a las búsquedas en la web y se cancelan los reintentos automáticos si el usuario aborta la operación.
- **Mayor seguridad:** Se exige conexión segura (HTTPS) para el proveedor de credenciales de Google. Además, los archivos locales `.env` ya no pueden sobrescribir variables delicadas de red (como proxies o certificados TLS).
- **Contenedor más seguro y limpio:** El entorno de pruebas en contenedor (sandbox) se actualizó a Node.js 22 y se eliminaron las herramientas globales `npm` y `npx` por defecto para reducir riesgos (se pueden activar si se necesitan).
- **Mejoras en agentes y comandos:** Se corrigió el análisis de comandos para evitar riesgos de seguridad, se añadió soporte para archivos de definición de agentes enlazados (symlinks) y se mejoró el reporte de errores en flujos con múltiples agentes.

## Cosas útiles
- **Instalación directa:** Se puede instalar mediante Node.js con el comando `npm install -g @google/gemini-cli`.
- **Paquetes modulares:** Incluye código reutilizable en TypeScript dentro de sus carpetas internas, como `@google/gemini-cli-sdk` y conectores al protocolo de contexto de modelos (MCP).

## Avisos
- **Requisitos:** Necesita tener instalado Node.js versión 20.0.0 o superior.
- **Licencia:** Apache-2.0 (código abierto, permite uso personal y comercial).
- **Costos:** La herramienta y su código son gratis, pero el acceso a la inteligencia artificial depende de las claves y cuotas de la API de Google Gemini o Google Cloud Vertex AI (Google suele ofrecer un nivel gratuito para desarrolladores, pero esto depende de tu cuenta y región: *sin confirmar* según tus límites actuales).
- **Límites:** Si utilizas el sandbox en contenedores y tus scripts requieren `npm` o `npx`, deberás habilitarlos explícitamente ya que ahora vienen desactivados de fábrica.

## ¿Sirve para sus proyectos?
**Sí.** 
- **Para automatizaciones:** Sí, es ideal para ejecutar comandos, procesar código y crear flujos automáticos desde la consola usando IA.
- **Para conectores a APIs:** Sí, ayuda a conectar flujos con la API de Gemini y el protocolo MCP.
- **Para modelos propios o apps web:** No de forma directa; está pensado para usarse como herramienta de terminal y exclusivamente con los servicios de Google Gemini, por lo que no sirve para desplegar modelos propios locales ni funciona como servidor para una aplicación web.
