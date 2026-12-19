# google-gemini/gemini-cli

_Se revisaron los cambios: 3 commits, 40 archivos._

EN UNA LÍNEA: Gemini CLI agregó control de confianza de carpetas antes de iniciar entornos aislados (sandbox) y mejoró cómo los subagentes manejan errores y se recuperan.

UTILIDAD: alta

## Qué es
- Es un agente de inteligencia artificial de código abierto para la terminal que usa Gemini de Google.
- Tiene 110 060 estrellas en su repositorio.
- Permite ejecutar tareas con inteligencia artificial directamente desde la línea de comandos.

## Qué cambió
Hechos:
- Ahora se verifica si una carpeta es de confianza antes de iniciar cualquier tipo de entorno aislado (sandbox), ya sea Docker, Podman, LXC o Seatbelt de macOS. Antes solo se hacía en macOS.
- Los archivos de sandbox del proyecto, como `.gemini/sandbox.bashrc` y los perfiles de macOS, solo se aplican si la carpeta es de confianza. Si no lo es, se omite el script o se detiene con un error.
- Al iniciar, se sincroniza la confianza con el IDE (por ejemplo, VS Code). Si el IDE ya confía en la carpeta, Gemini CLI lo respeta sin preguntar de nuevo.
- En el entorno aislado de macOS Seatbelt, el caché de npm se movió de `~/.npm` a `~/.cache/.gemini/npm`.
- Los contenedores reciben las variables `GEMINI_CLI_TRUST_WORKSPACE` y `GEMINI_RESTRICTED_MODE` para saber si la carpeta es de confianza.
- Docker agrega `host.docker.internal` solo cuando usa la red predeterminada (con acceso a red y sin proxy). Si no hay acceso a red o hay un proxy, usa una red interna y no agrega ese nombre de host.
- Los subagentes locales pueden intentar recuperarse una vez de ciertos errores del modelo (llamadas a funciones malformadas, entre otros) si no es el primer turno.
- Se evita ejecutar dos veces la misma llamada a función con el mismo identificador cuando la gestión de contexto está activa.
- Si falla la compresión del historial de chat, el subagente continúa sin comprimir, a menos que el usuario cancele la operación.
- Los errores de los subagentes se muestran al modelo principal de forma estructurada: categoría, detalles, progreso y próximos pasos, sin mostrar claves de API ni JSON crudo de Google.
- El cliente del IDE registra los manejadores de mensajes antes de conectarse, para no perder avisos iniciales de confianza.

Suposiciones:
- Estos cambios hacen que la herramienta sea más segura para usar en proyectos compartidos o de terceros. (sin confirmar)
- La recuperación automática de errores del modelo evita que los subagentes fallen con frecuencia. (sin confirmar)

## Cosas útiles
- Código de ejemplo para decidir si esperar la confianza del IDE antes de iniciar (archivo `ideTrust.ts`).
- Ejemplos de pruebas automatizadas para confianza de carpetas y entornos aislados.
- Perfiles de entorno aislado integrados para macOS (permissive, restrictive, strict) con opciones de red directa o por proxy.
- Opción de crear archivos `.gemini/sandbox.bashrc` para personalizar el entorno del contenedor.
- Variables de entorno: `GEMINI_CLI_TRUST_WORKSPACE`, `GEMINI_RESTRICTED_MODE`, `GEMINI_SANDBOX_PROXY_COMMAND`.
- Código reutilizable para formatear errores de subagentes de forma legible (`formatSubagentErrorForModel`, `formatSubagentErrorSummary`).

## Avisos
- Requiere tener instalado Gemini CLI y, para usar entornos aislados, Docker, Podman, LXC o Seatbelt según el sistema operativo.
- Algunos perfiles de entorno aislado restringen lectura, escritura y red; revisar antes de usar en proyectos sensibles.
- La confianza de carpeta se guarda en `~/.gemini/trustedFolders.json`.
- Licencia: Apache-2.0 (se indica en los encabezados de los archivos de código).
- El material no menciona precios, pero usar la API de Gemini de Google puede tener costos según su propio plan. (sin confirmar)
- Los archivos de entorno aislado del proyecto solo funcionan si la carpeta está marcada como de confianza.

## ¿Sirve para sus proyectos?
Sí. Es útil para proyectos personales con inteligencia artificial gratis, conectores a APIs y automatizaciones porque permite ejecutar agentes de IA en la terminal con control de seguridad y aislamiento. Sin embargo, si solo se necesita una llamada simple a una API sin terminal ni entorno aislado, puede ser más complejo de lo necesario.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
