# NVIDIA/NemoClaw

_Se revisaron los cambios: 6 commits, 40 archivos._

EN UNA LÍNEA: NVIDIA actualizó NemoClaw, su herramienta para ejecutar agentes de IA como Hermes y OpenClaw dentro de OpenShell con inferencia gestionada, con mejoras en el asistente de configuración y en las pruebas automáticas.

UTILIDAD: baja

## Qué es
- NemoClaw es un repositorio de NVIDIA en GitHub con 23.232 estrellas.
- Según su descripción, sirve para ejecutar agentes como Hermes, LangChain Deep Agents y OpenClaw de forma más segura dentro de NVIDIA OpenShell con inferencia gestionada.
- El material muestra cambios recientes en su código fuente, documentación y flujos de integración continua (CI).
- No se confirma si el uso de NVIDIA OpenShell o la inferencia gestionada tiene costo. (sin confirmar)

## Qué cambió
- Se agregó la opción `--write-only` al comando `nemoclaw onboard` para guardar el archivo YAML del despliegue sin ejecutar plan ni apply.
- El comando `onboard` ahora puede continuar desde guardar el YAML hasta mostrar el plan, pedir confirmación y aplicar el despliegue.
- Se agregó un reporte de sesión para agentes con versión v1.3, que incluye una clave de sesión de 12 caracteres hexadecimales en lugar del ID completo.
- Se estandarizaron los nombres de las herramientas (harness) y los modelos en los reportes de sesión.
- Se mejoró el CI para macOS: se saltan pruebas innecesarias en darwin_arm64 y se combinan las pruebas del instalador.
- Se agregaron pruebas del instalador tipo `curl | sh` en Linux y macOS.
- Se agregó código para abrir automáticamente una URL en el navegador tras iniciar OpenShell (solo en sistemas tipo Unix).
- Se agregó un menú interactivo en la terminal para elegir cómo usar el agente tras aplicarlo (terminal, panel web o salir y mostrar comandos).
- Se agregó manejo de errores temporales de bloqueo de archivos en Windows al eliminar paquetes sin firmar.
- Se actualizó la documentación de `onboard`, `first-deployment`, referencia de CLI, notas de versión y pruebas.
- Que estos cambios ya están disponibles para todos los usuarios y no solo en una rama de desarrollo. (sin confirmar)

## Cosas útiles
- Ejemplo de código en Rust para crear un asistente de configuración (onboarding) que guarda YAML y ejecuta plan y apply.
- Ejemplo de código para manejar credenciales sensibles sin pedirlas dos veces entre plan y apply.
- Ejemplo de código para mostrar progreso de instalación sin una barra de marca grande (modo embebido).
- Ejemplo de código para un menú interactivo en la terminal (`select_inline`).
- Plantilla de reporte de sesión de agente (`.github/SESSION_REPORT_TEMPLATE.md`).
- Script de instalador tipo `curl | sh` en `tools/release/curl-installer/install.sh`.
- Que estos ejemplos se pueden copiar y usar en otros proyectos sin restricciones adicionales. (sin confirmar)

## Avisos
- El código está principalmente en Rust.
- El comando `onboard` requiere una terminal interactiva en entrada y salida de errores.
- Algunos cambios de CI son internos de NVIDIA y pueden no aplicarse a otros proyectos.
- El instalador `curl | sh` no instala Docker ni otros requisitos previos.
- Licencia del repositorio completo: no se confirma solo con este material, aunque algunos archivos nuevos tienen encabezado Apache-2.0. (sin confirmar)
- Costos de inferencia gestionada de NVIDIA: no se mencionan en el material. (sin confirmar)

## ¿Sirve para sus proyectos?
No. Está diseñado para desplegar agentes específicos de NVIDIA (Hermes, OpenClaw) dentro de OpenShell, no para conectores a APIs genéricos, modelos propios ni apps web. Aunque tiene ejemplos de código reutilizables (manejo de credenciales, menús de terminal, progreso), están ligados a Rust y al ecosistema de NVIDIA, por lo que no es una herramienta directa para proyectos personales de IA gratis ni automatizaciones web.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
