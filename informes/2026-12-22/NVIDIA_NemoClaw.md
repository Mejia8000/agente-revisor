# NVIDIA/NemoClaw

_Se revisaron los cambios: 5 commits, 52 archivos._

EN UNA LÍNEA: NemoClaw es una herramienta de NVIDIA para ejecutar agentes de inteligencia artificial, como Hermes y OpenClaw, de forma más segura dentro de OpenShell.
UTILIDAD: alta

## Qué es
Hechos del material:
- Es un repositorio de NVIDIA llamado NemoClaw con 23.262 estrellas según la información revisada.
- Su descripción dice que sirve para ejecutar agentes como Hermes, LangChain Deep Agents y OpenClaw dentro de NVIDIA OpenShell, con inferencia gestionada.
- Permite configurar y desplegar agentes aislados desde un archivo YAML.
- Se eligen agentes, modelos, herramientas y acceso a red, y se aplican los cambios con una CLI o un SDK de Rust.
- Existe una CLI en la versión 0.1.0 y un instalador de un comando a partir de la versión 0.1.2 para Linux y macOS con chip Apple.
- En Windows ARM64 no hay paquete listo; se debe instalar desde código fuente en WSL2.

Suposiciones (sin confirmar):
- Que se puede usar sin costo en proyectos personales.
- Que todos los modelos mencionados son gratuitos o están disponibles sin pagar.

## Qué cambió
Hechos del material (últimos 5 commits y cambios en archivos):
- Se restringieron las credenciales de API para que solo funcionen con las herramientas MCP permitidas.
- Se eliminó código repetido en las revisiones de estado de llama.cpp y NIM y en el inicio de procesos secundarios.
- Las pasarelas Docker gestionadas ahora pueden confiar en destinos HTTPS privados usando un archivo adicional de certificados CA.
- Se agregó documentación y un ejemplo para observar el enfoque de una ventana de escritorio con Pi y NOCA.
- Se aclaró que el instalador de un comando se incluye a partir de la versión 0.1.2.
- Se agregó soporte para reglas MCP en integraciones de API: se pueden permitir métodos y herramientas específicas en un endpoint exacto.
- Se agregó un campo mountpoint para el volumen de Docker de la pasarela.
- Se cambió el formato interno de registro de la versión 37 a la 39.
- Se agregó el ejemplo noca.yaml y documentación para confiar en certificados privados en Docker.

Suposiciones (sin confirmar):
- Que estos cambios ya están publicados en una versión disponible para descargar.

## Cosas útiles
- Ejemplo de configuración: examples/features/noca.yaml (Pi y NOCA).
- Documentación de uso: docs/build-deploy/usage.md (sección sobre confiar en destinos HTTPS privados en Docker).
- Referencia de configuración: docs/reference/configuration.md (campos additionalCaBundle, mcp y reglas de API).
- Esquema JSON: schemas/nemoclaw-v1alpha1.schema.json (incluye la definición McpPolicy).
- Código reutilizable en Rust: crates/nemoclaw-sdk, crates/nemoclaw-openshell y crates/nemoclaw-runtime.
- Ejemplo de política MCP: permitir solo initialize, notifications/initialized, tools/list y tools/call para la herramienta get_quote.
- Instalador de un comando para Linux y macOS Apple silicon (desde la versión 0.1.2).

## Avisos
Requisitos:
- Se necesita Docker instalado para usar la pasarela gestionada en Docker.
- Se necesita un archivo YAML de configuración y variables de entorno para las credenciales (por ejemplo, BOOKINGS_API_KEY, NOCA_OBSERVER_TOKEN, DESKTOP_CA_FILE).
- Para certificados privados, el archivo debe ser PEM, contener solo certificados públicos, sin claves privadas, y respetar un límite de tamaño.

Licencia:
- Algunos archivos muestran licencia Apache-2.0, pero el material no especifica la licencia completa del repositorio (sin confirmar).

Costos:
- El material no menciona precios. La inferencia gestionada podría tener costos asociados (sin confirmar).

Límites:
- Las reglas MCP solo se permiten en un endpoint HTTP o HTTPS exacto y no se pueden combinar con reglas REST en la misma integración.
- Si APF (Agent Policy Fabric) administra los perfiles de credenciales, no se puede usar el campo mcp en la integración.
- El bundle de certificados de destino solo está disponible para pasarelas gestionadas de Docker, no para Podman, Kubernetes ni OpenShift (según los límites documentados).
- En Windows ARM64 no hay paquete nativo; se requiere WSL2 y código fuente.
- Las direcciones wss:// no aceptan parámetros de consulta y OpenShell cierra la conexión si el cliente envía un mensaje binario.

Riesgos:
- El ejemplo noca.yaml tiene valores de ejemplo (imagen con ceros, desktop.example.com) y no funciona sin modificaciones (sin confirmar que funcione tal cual).
- El acceso a Bash en el sandbox de Pi permite ejecutar otros comandos, no solo el de observación.

## ¿Sirve para sus proyectos?
Sí. Sirve para proyectos personales con IA gratis porque permite crear conectores a APIs (REST y MCP), usar modelos propios (llama.cpp, NIM o compatibles con OpenAI) y armar automatizaciones con agentes aislados. Requiere instalar Docker y manejar credenciales y archivos de configuración, y no se confirma que sea gratuito en todos los casos (sin confirmar).

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
