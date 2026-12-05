# NVIDIA/NemoClaw

_Se revisaron los cambios: 4 commits, 93 archivos._

EN UNA LÍNEA: NVIDIA actualizó NemoClaw para reforzar la seguridad de npm, registrar eventos de enrutamiento en Hermes y crear un flujo automático de documentación para la rama v1.

UTILIDAD: baja

## Qué es
NemoClaw es un repositorio de NVIDIA con 23,149 estrellas. Sirve para ejecutar agentes como Hermes, LangChain Deep Agents y OpenClaw de forma más segura dentro de NVIDIA OpenShell, con inferencia gestionada. Incluye scripts de instalación, flujos de integración continua en GitHub Actions, código de agentes y pruebas.

## Qué cambió
Hechos:
- Se actualizó la librería cross-spawn de la versión 7.1.0 a la 7.1.1 en muchos archivos de configuración y bloqueo, por seguridad contra inyección de comandos en Windows.
- Se agregó el archivo agents/hermes/plugin/switchyard_events.py, que registra eventos de enrutamiento de Switchyard sin mostrar datos privados como preguntas, respuestas o credenciales.
- Se agregaron pruebas para ese archivo en test/agents/hermes/hermes-switchyard-events.test.ts.
- Se creó el flujo de GitHub Actions .github/workflows/post-merge-docs-v1.yaml para generar y revisar documentación de la rama v1 después de fusiones.
- Se modificó install.sh para avisar que NemoClaw v1 está disponible y que el script instala la versión Classic.
- Se actualizó docs/AUTOMATION.md con instrucciones para la documentación de v1 después de fusiones.
- Se cambiaron referencias en flujos de CI a versiones nuevas de las acciones setup-reviewed-npm y prepare-e2e.
- Se agregaron scripts para validar archivos de npm y migrar el tar incluido a la versión 8.1.0 en Linux.
- Se actualizaron checksums (hashes) en Dockerfiles y archivos de CI para paquetes y bloqueos.

Suposiciones sin confirmar:
- Que la actualización de cross-spawn corrige un problema de seguridad sin causar fallos en otros sistemas.
- Que el nuevo archivo de eventos de Hermes funciona correctamente en entornos reales.
- Que el flujo de documentación de v1 se usará para mantener actualizada la documentación de esa rama.

## Cosas útiles
- Código para validar archivos de npm en Linux: scripts/lib/validate-managed-archive.py
- Código para migrar el tar incluido de npm a la versión 8.1.0: scripts/lib/patch-bundled-npm-tar.mts
- Código para registrar eventos de enrutamiento en Hermes sin exponer datos privados: agents/hermes/plugin/switchyard_events.py
- Pruebas reutilizables para flujos de documentación post-merge: test/helpers/post-merge-docs-fixtures.ts
- Licencia Apache-2.0 en los archivos nuevos
- Herramientas gratis mencionadas: GitHub Actions, Node.js, Python, npm

## Avisos
- Requisitos: Node.js 24.22.1, Python y Linux para algunas validaciones de npm.
- Licencia: Apache-2.0 para los archivos nuevos; el resto del repositorio puede tener otras licencias.
- Costos: no se mencionan costos directos en el material; usar inferencia gestionada de NVIDIA podría tener costo (sin confirmar).
- Límites: algunas validaciones de npm solo funcionan en Linux; macOS y Windows nativo conservan la instalación oficial de npm.
- Riesgos: cambios en flujos de CI pueden afectar compilaciones y despliegues; actualizar dependencias de seguridad requiere probar compatibilidad.

## ¿Sirve para sus proyectos?
No. Está enfocado en infraestructura de agentes de NVIDIA (OpenShell, Hermes, OpenClaw) y flujos de CI/CD empresariales, no en proyectos personales simples con IA gratis, apps web o automatizaciones básicas. No parece ofrecer conectores a APIs o modelos propios listos para usar en ese contexto.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
