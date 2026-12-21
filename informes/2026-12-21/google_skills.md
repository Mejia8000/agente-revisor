# google/skills

_Se revisaron los cambios: 1 commits, 9 archivos._

EN UNA LÍNEA: Actualización menor de versión a la 1.1.27, corrección de formato de enlaces en la documentación y adición de la página web del complemento.

UTILIDAD: Baja

## Qué es
Es un repositorio de Google que contiene complementos y habilidades ("skills") para que asistentes o agentes de inteligencia artificial (como Claude, Gemini, etc.) puedan conectarse y trabajar con servicios de Google Cloud mediante el protocolo MCP (Model Context Protocol).

## Qué cambió
* Se aumentó el número de versión del complemento `google-cloud-developer` de la `1.1.26` a la `1.1.27` en todos sus archivos de configuración.
* Se agregó la dirección web oficial (`homepage`) dentro del archivo de configuración para Claude Code.
* Se cambió el formato de texto de las direcciones web permitidas (lista blanca de dominios de GitHub y Google) dentro de las tablas de los manuales de lectura (archivos README).

## Cosas útiles
* **Referencia de conexión MCP:** Muestra cómo configurar un servidor MCP remoto (`https://developerknowledge.googleapis.com/mcp`) enviando credenciales o claves API en las cabeceras.
* No se agregaron nuevos modelos ni código ejecutable nuevo en este cambio.

## Avisos
* **Requisitos:** Requiere una clave de API (`DEVELOPERKNOWLEDGE_API_KEY`) o autenticación de Google Cloud (`google_credentials`), además de tener instalado `gcloud` si se ejecutan comandos en la nube.
* **Costos:** Interactuar con la nube de Google puede generar cobros según los servicios que utilices (sin confirmar si la API de `developerknowledge` tiene costo o límite de uso gratuito).
* **Riesgos:** La configuración otorga permisos al asistente de IA para consultar documentación oficial y ejecutar acciones sobre proyectos de Google Cloud.

## ¿Sirve para sus proyectos?
No. Este cambio puntual solo ajusta textos de documentación y sube el número de versión. Aunque el proyecto general sirve para conectar agentes a Google Cloud, este cambio en concreto no aporta funciones nuevas, conectores listos para usar en tus apps web ni modelos de IA gratuitos.
