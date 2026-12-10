# google-gemini/gemini-cli

_Se revisaron los cambios: 5 commits, 20 archivos._

EN UNA LÍNEA: Actualización del agente de terminal de Gemini con mayor seguridad en conexiones HTTPS, protección de variables de entorno y mejoras al importar configuraciones.

UTILIDAD: Media

## Qué es
Es un programa oficial de código abierto que funciona como un asistente inteligente en la terminal o consola de comandos, permitiendo interactuar con los modelos de IA de Google Gemini para tareas de desarrollo y comandos del sistema.

## Qué cambió
- **Exigencia de HTTPS en credenciales:** Ahora el proveedor de autenticación de Google (`GoogleCredentialProvider`) rechaza de forma obligatoria cualquier dirección que use `http://` sin cifrar, exigiendo estrictamente `https://`.
- **Protección contra manipulación de red en `.env`:** Los archivos `.env` que estén dentro de una carpeta de trabajo o proyecto ya no pueden modificar proxies ni certificados TLS (variables como `HTTP_PROXY`, `HTTPS_PROXY` o `NODE_TLS_REJECT_UNAUTHORIZED`). Solo se aceptan si están configuradas en la carpeta personal del usuario, evitando desvíos maliciosos de tráfico.
- **Avisos al migrar reglas desde Claude:** Al convertir configuraciones automáticas (hooks) provenientes de Claude Code, el sistema ahora detecta y advierte cuando se usa la opción no compatible `compact` en el evento de inicio de sesión (`SessionStart`), sugiriendo usar `PreCompress` en su lugar.
- **Novedades en versiones v0.73.0 y v0.74.0:** Soporte para cerrar sesiones en el protocolo de clientes de agentes (ACP), control de tiempos máximos en búsquedas web y actualización de los entornos Docker a Node.js 22.

## Cosas útiles
- **Instalación directa:** Se puede instalar mediante Node.js con el comando `npm install -g @google/gemini-cli`.
- **Compatibilidad con MCP:** Cuenta con conectores preparados para el protocolo estándar de herramientas de IA (Model Context Protocol).
- **Código de seguridad reutilizable:** El repositorio incluye ejemplos claros en TypeScript para validar protocolos web y bloquear variables de entorno inseguras antes de ejecutarlas en proyectos con Node.js.

## Avisos
- **Requisitos de sistema:** Requiere tener instalado Node.js en su versión 20.0.0 o superior.
- **Licencia:** Es software libre bajo la licencia Apache 2.0.
- **Riesgos de configuración:** Si tenías configurado un servidor local con `http://` para autenticación con Google, fallará de inmediato hasta que uses HTTPS.
- **Costos y límites:** La herramienta es gratis, pero el acceso a la inteligencia artificial depende de las claves y límites de la API de Google Gemini o Google Cloud (se asume que aplican las tarifas y cuotas habituales de Google, sin confirmar en el material analizado).

## ¿Sirve para sus proyectos?
- **Para automatizaciones:** **Sí**, porque está diseñado justamente para ser controlado desde la consola y ejecutar tareas o comandos automatizados mediante IA.
- **Para apps web y modelos propios:** **No**, ya que es una aplicación para la línea de comandos y no una librería para construir páginas web, ni está orientada a cargar modelos locales propios, sino a conectarse a los servicios de Google Gemini.
