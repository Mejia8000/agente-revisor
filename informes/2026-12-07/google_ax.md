# google/ax

_Se revisaron los cambios: 2 commits, 10 archivos._

EN UNA LÍNEA: Google actualizó su runtime de agentes AX a la versión 0.4.0 y agregó un script para publicar versiones de forma automática.

UTILIDAD: baja

## Qué es
- AX (Agent Executor) es el runtime de código abierto de Google para orquestar agentes.
- El repositorio google/ax tiene 15 116 estrellas.
- La documentación ahora se refiere a la versión v0.4.0.
- Se instala con un comando curl que descarga install.sh desde GitHub.
- Todo se define con manifiestos ax.io/v1alpha1 y se aplica con un solo comando.
- Requiere un cluster Kubernetes, Agent Substrate v1.0.0, PostgreSQL, gVisor, Go 1.27.4, Docker, kubectl y Make.

## Qué cambió
- Se agregó el archivo hack/release/cut-release.sh para validar ramas y publicar etiquetas de versión.
- Se agregó hack/release/cut-release_test.sh con pruebas de ese script.
- El workflow de GitHub Actions ahora ejecuta pruebas de los scripts de release.
- El comando de instalación ya no pide una versión específica (AX_VERSION=v0.4.0-rc.2); ahora descarga el instalador desde releases/latest/download/install.sh.
- La guía de instalación pasó de la versión "development baseline" a v0.4.0.
- Se subió el requerimiento de Go de 1.27.3 a 1.27.4.
- Se actualizaron los identificadores de versión de AX y Agent Substrate en la guía.
- Se agregó la imagen ax-runner-volume con su propio digest de seguridad.
- Se actualizó el digest de la imagen ax-runner en ejemplos y documentación.
- La documentación de releases ahora describe un proceso con ramas release-X.Y y chequeos de CI antes de crear el tag.
- Se eliminó la sección "Before the first release" de la documentación.

## Cosas útiles
- Instalador install.sh para la CLI ax en Linux y macOS (gratis).
- Ejemplo examples/simple.yaml reutilizable para crear una tarea simple.
- Imágenes de contenedor en ghcr.io/google/ax/ (ax-server, ax-runner, ax-runner-volume).
- Opción de instalación local con Kind mediante ax local start.
- Script cut-release.sh para gestionar versiones en proyectos similares (sin confirmar que sirva fuera de este repositorio).

## Avisos
- Requisitos altos: cluster Kubernetes, Agent Substrate, gVisor, PostgreSQL, Go 1.27.4, Docker con imágenes linux/amd64, kubectl y OpenSSL.
- El kernel del trabajador debe soportar OverlayFS con lowerdir+ (Linux 6.8 o más reciente).
- ax ssh se conecta por el router atenet con mTLS en el puerto 443; usa el puerto 80 solo si falla la configuración TLS o el reenvío de puerto 443.
- Los scripts nuevos están bajo licencia Apache 2.0.
- Para publicar una versión se requieren permisos de administrador en el repositorio (protect-tags) y que las suites de CI (Go y E2E) estén verdes.
- No es una herramienta ligera para conectar APIs; es un entorno de orquestación de agentes con infraestructura compleja.

## ¿Sirve para sus proyectos?
No. Sus proyectos son personales, con IA gratis, conectores a APIs, modelos propios, apps web y automatizaciones. AX requiere infraestructura pesada (Kubernetes, gVisor, Substrate, PostgreSQL) y está diseñado para orquestar agentes, no para hacer conectores simples ni apps web ligeras.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
