# NVIDIA/NemoClaw

_Se revisaron los cambios: 5 commits, 33 archivos._

EN UNA LÍNEA: Actualización interna de mantenimiento que simplifica el escaneo de seguridad con Grype, retira la mención a un servidor MCP roto y refuerza los requisitos de publicación.

UTILIDAD: Baja

## Qué es
NVIDIA NemoClaw es una plataforma para ejecutar agentes de inteligencia artificial (como Hermes o OpenClaw) dentro de entornos seguros y aislados (sandboxes mediante NVIDIA OpenShell), conectándolos con inferencia de modelos gestionada.

## Qué cambió
- **Escaneo de seguridad simplificado:** Se eliminó un sistema propio en formato JSON para gestionar excepciones de vulnerabilidades y se reemplazó por la configuración nativa de la herramienta Grype (`grype-ignore.yaml`), además de combinar directamente los reportes SARIF que genera Grype.
- **Retirada de servidor MCP en la documentación:** Se quitó la opción de consultar la documentación mediante un servidor MCP (Model Context Protocol), ya que devolvía error 404; ahora se indica a los agentes que lean directamente los archivos Markdown y el índice `llms.txt`.
- **Control estricto de versiones:** Ahora el sistema de integración continua (`nemoclaw-build`) exige que exista una entrada de notas de la versión en `docs/changelog/` antes de permitir etiquetar y publicar una versión definitiva.
- **Control de dependencias internas:** Se agregaron pruebas automáticas para evitar que los módulos internos de proveedores (*providers*) dependan directamente del paquete principal `nemoclaw-sdk`.
- **Limpieza de pruebas:** Se eliminaron pruebas antiguas y simuladores complejos de flujos de trabajo de GitHub Actions.

## Cosas útiles
- **Ejemplo de configuración de Grype:** El archivo `.github/security/grype-ignore.yaml` sirve como referencia práctica de cómo estructurar exclusiones de vulnerabilidades (CVEs fijados a versiones específicas) si usas Grype en tus propios contenedores.
- **Rutas Markdown para agentes:** Muestra el patrón recomendado por el proyecto de exponer documentación limpia en formato Markdown plano (`.md`) e índices `llms.txt` para alimentar asistentes o agentes de código sin necesidad de servidores MCP adicionales.

## Avisos
- **Servidor MCP no disponible:** Si intentabas conectar asistentes de IA a la documentación de NemoClaw mediante MCP, no funcionará; debes usar las URLs en Markdown.
- **Herramientas necesarias:** El sistema de compilación y empaquetado requiere Rust y herramientas específicas como Grype 0.121.3 si se ejecutan las auditorías locales.
- **Licencia:** El repositorio utiliza la licencia Apache 2.0.

## ¿Sirve para sus proyectos?
**No.** Esta actualización incluye exclusivamente cambios internos de infraestructura (flujos de trabajo de GitHub Actions, reglas de arquitectura en Rust y auditoría de vulnerabilidades en contenedores). No añade APIs gratuitas, ni modelos nuevos listos para usar, ni componentes para aplicaciones web o automatizaciones personales.
