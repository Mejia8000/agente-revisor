# NVIDIA/NemoClaw

_Se revisaron los cambios: 2 commits, 34 archivos._

EN UNA LÍNEA: NemoClaw reemplaza el comando de compilación por una exportación a OpenTofu (HCL) con traspaso de estado y simplifica el inicio rápido con asistentes interactivos para agentes como Hermes.

UTILIDAD: Baja

## Qué es
Es una herramienta de NVIDIA para ejecutar agentes de inteligencia artificial (como Hermes o OpenClaw) dentro de entornos aislados y seguros (contenedores o sandboxes llamados OpenShell), gestionando su infraestructura con motores como Docker y herramientas de despliegue como OpenTofu.

## Qué cambió
* **Eliminación y unificación de comandos:** Se quitó el comando `nemoclaw compile`. Su función ahora se realiza con `nemoclaw export --format hcl`.
* **Traspaso de infraestructura a OpenTofu:** Ahora puedes ejecutar `nemoclaw export --format hcl --output <carpeta>` sin especificar un archivo YAML; esto toma un despliegue que ya está funcionando, copia su archivo de estado (`terraform.tfstate`) y crea un proyecto OpenTofu independiente para gestionarlo sin la herramienta CLI de NemoClaw.
* **Validaciones estrictas:** La exportación a HCL se rechaza si hay procesos de creación o destrucción pendientes, si el estado no coincide o si se intenta usar en clústeres gestionados de Kubernetes u OpenShift.
* **Mejoras en la guía de inicio:** La guía inicial ahora permite desplegar tanto OpenClaw como Hermes usando el comando asistido `nemoclaw onboard`, evitando tener que descargar y modificar archivos de configuración YAML manualmente.

## Cosas útiles
* **Asistente `nemoclaw onboard`:** Una herramienta interactiva en terminal que hace preguntas paso a paso para generar la configuración del despliegue sin escribir código.
* **Conexión a APIs compatibles con OpenAI:** Permite configurar endpoints propios o externos (locales o en la nube) usando la variable de entorno `COMPATIBLE_API_KEY`.
* **Comandos de prueba documentados:** Ejemplos listos para terminal que envían una consulta de prueba al agente y extraen la respuesta limpia en formato JSON usando la herramienta `jq`.

## Avisos
* **Cambio incompatible:** Los scripts o flujos que usaban `nemoclaw compile` fallarán; deben actualizarse a `nemoclaw export --format hcl`.
* **Requisitos del sistema:** Requiere Linux o macOS (con procesador Apple Silicon), además de Docker en funcionamiento. En Windows es obligatorio usar WSL2 (Ubuntu), no funciona directamente en la consola de Windows.
* **Requisitos de modelos:** El agente Hermes exige modelos que admitan una ventana de contexto de al menos 64.000 tokens.
* **Telemetría:** La herramienta envía datos de uso a NVIDIA al terminar operaciones; se puede apagar definiendo la variable de entorno `NEMOCLAW_DISABLE_TELEMETRY=1`.
* **Costos y consumo:** El uso de APIs externas (como NVIDIA Endpoints u OpenRouter) puede generar cobros según el proveedor que elijas.
* **Licencia:** Apache-2.0.

## ¿Sirve para sus proyectos?
**No.** 
Para proyectos personales con APIs gratuitas, consumo de modelos propios, aplicaciones web y automatizaciones habituales, NemoClaw añade demasiada complejidad técnica innecesaria. Es una plataforma orientada a la seguridad e infraestructura empresarial (orquestación mediante Docker/OpenTofu y aislamiento estricto de agentes en contenedores). Para conectar APIs y hacer scripts o automatizaciones estándar, es mucho más directo usar librerías ligeras en Python o Node.js sin montar esta capa de contenedores.
