# google/mcp

_Se leyeron 5,861 de 5,861 líneas de código._

EN UNA LÍNEA: Este repositorio de Google ofrece servidores y ejemplos de código para conectar inteligencia artificial con servicios de Google Cloud usando el protocolo MCP.

UTILIDAD: media

## Qué es
- Es un repositorio público de Google en GitHub llamado google/mcp con 4804 estrellas.
- Contiene servidores MCP (Model Context Protocol) oficiales de Google, tanto remotos (gestionados por Google en su nube) como de código abierto para ejecutar en tu propia computadora.
- Incluye guías para instalar estos servidores en Google Cloud y ejemplos de aplicaciones listas para usar.
- Los servidores remotos incluyen BigQuery, Cloud Storage, Cloud SQL, Compute Engine, Google Maps, Firestore, Spanner, Kubernetes Engine y más.
- Los servidores de código abierto incluyen Google Workspace, Firebase, Google Analytics, gcloud CLI, Chrome DevTools, Angular, Flutter/Dart y otros.
- Tiene ejemplos de aplicaciones: "Launch My Bakery", "Allstrides" y "petpassport".
- El código está bajo licencia Apache 2.0, que permite usarlo, modificarlo y compartirlo.
- El repositorio advierte que no es un producto oficialmente soportado de Google y que es solo para fines de demostración.

## Qué hay nuevo
- El material no muestra fechas de lanzamiento, por lo que no se puede confirmar si es reciente.
- Presenta servidores MCP de Google como una forma de conectar modelos de inteligencia artificial con bases de datos, mapas y otros servicios de la nube de Google.

## Cosas útiles
- Lista de servidores MCP remotos con enlaces a su documentación (BigQuery, Cloud Storage, Maps, etc.).
- Lista de servidores MCP de código abierto con enlaces a sus repositorios (Google Workspace, Firebase, gcloud CLI, Chrome DevTools, etc.).
- Ejemplo de código Python para crear datos de prueba (generate_seed.py y seed_data.sql).
- Script bash para iniciar una aplicación web (start_allstrides.sh).
- Backend en Node.js/TypeScript con Express, base de datos SQLite, chat en tiempo real (WebSocket) y autenticación (JWT) (carpeta server de Allstrides).
- Frontend en React/TypeScript con pantallas de eventos, chat, perfil de usuario e inicio de sesión (carpeta frontend de Allstrides).
- Agentes de ejemplo en Python que usan BigQuery y Google Maps a través de MCP (petpassport y launchmybakery).
- Scripts para configurar Google Cloud (setup_env.sh, setup_bigquery.sh) y limpiar recursos (cleanup_env.sh).
- Código de ejemplo para conectar a MCP usando MCPToolset y StreamableHTTPConnectionParams en Python.
- Licencia Apache 2.0 (herramienta gratuita para usar y reutilizar).

## Avisos
- Varios scripts requieren una cuenta de Google Cloud y la herramienta gcloud instalada y configurada (hecho).
- Muchos ejemplos dependen de APIs de Google Cloud (BigQuery, Maps, AI Platform, etc.) que pueden tener costo; el material no muestra los precios (sin confirmar).
- El repositorio dice explícitamente que no es un producto oficialmente soportado de Google y que es solo para demostración (hecho).
- No es elegible para el programa de recompensas por vulnerabilidades de código abierto de Google (hecho).
- El código menciona modelos como gemini-2.5-pro, gemini-3.5-flash y gemini-3.1-flash-image-preview, pero el material no confirma si son gratuitos ni si están disponibles para todos (sin confirmar).
- Para usar los servidores MCP remotos hay que habilitarlos en Google Cloud (hecho).
- Algunos ejemplos piden una clave de API de Google Maps (hecho).

## ¿Sirve para sus proyectos?
Sí, con condiciones.
Sirve como referencia y como código reutilizable para proyectos personales con IA, conectores a APIs (por ejemplo, Google Maps y BigQuery), apps web (como el ejemplo Allstrides con React y Node.js) y automatizaciones (agentes que usan MCP y ADK).
Sin embargo, no es completamente gratuito sin confirmar, porque depende de servicios de Google Cloud que pueden cobrar por uso. Además, al ser solo para demostración y no estar oficialmente soportado, no se recomienda para proyectos críticos sin probarlo primero.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
