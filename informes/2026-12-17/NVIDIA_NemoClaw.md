# NVIDIA/NemoClaw

_Se revisaron los cambios: 5 commits, 59 archivos._

EN UNA LÍNEA: NemoClaw es una herramienta de NVIDIA para instalar y ejecutar agentes de IA de forma segura con OpenShell, ahora con instalación por un comando y mejoras en credenciales y Kubernetes.

UTILIDAD: media

## Qué es
Hechos:
- Es un repositorio de NVIDIA con más de 23 000 estrellas.
- Permite ejecutar agentes como Hermes, LangChain Deep Agents y OpenClaw dentro de NVIDIA OpenShell con inferencia gestionada.
- Se configura con un archivo YAML y se despliega mediante una línea de comandos o un kit de desarrollo de Rust.
- Incluye un instalador para Linux y macOS (Apple silicon) que se ejecuta con un solo comando tipo `curl | sh`.

Suposiciones (sin confirmar):
- Que es gratuito para proyectos personales.

## Qué cambió
Hechos:
- Se agregó un instalador de un comando que descarga la versión, verifica su suma de verificación SHA-256, la instala y puede iniciar la configuración guiada (onboarding).
- Las credenciales ahora se pueden leer desde un archivo cuyo camino está en una variable `NOMBRE_FILE`, además de las variables de entorno. El archivo tiene límite de 64 kilobytes y los errores no revelan su camino ni contenido.
- En Kubernetes y OpenShift, si no se indica un kubeconfig, la herramienta se conecta directamente al servicio interno de la pasarela en lugar de abrir siempre un reenvío de puerto local.
- Se mejoró la validación de archivos de modelos para detectar conflictos entre carpetas y archivos sin escaneos lentos.
- Al destruir recursos, se muestran los nombres esperados de volúmenes, redes, contenedores y la subred configurada, aunque ya no existan.
- Se agregaron pruebas automáticas del instalador para Linux y macOS.

Suposiciones (sin confirmar):
- Que estos cambios ya están disponibles en una versión publicada para usuarios finales.

## Cosas útiles
Hechos:
- Instalador `curl | sh` para Linux y Apple silicon macOS, incluido en el repositorio bajo `tools/release/curl-installer`.
- Código de ejemplo en Rust para leer credenciales desde variables de entorno o archivos.
- Documentación de referencia para la línea de comandos, configuración, proveedor y Kubernetes.
- Ejemplos de despliegue en Kubernetes, OpenShift y Podman.

Suposiciones (sin confirmar):
- Que ese código se puede reutilizar en otros proyectos sin cambios importantes.

## Avisos
Hechos:
- Requiere Linux AMD64 o ARM64 con glibc 2.35 o superior, o Apple silicon macOS.
- Se necesitan `curl`, `tar`, `gzip`, `mktemp` y `sha256sum` o `shasum`.
- Windows no tiene paquete nativo; se recomienda WSL2 o el instalador de Windows por separado.
- El instalador verifica la suma de verificación, pero no verifica comprobaciones de origen por defecto.
- Las credenciales desde archivo deben ser texto UTF-8, no vacías tras quitar saltos de línea, y máximo 64 kilobytes.
- La subred de una red se reserva solo mientras esa red exista.
- Algunos archivos nuevos indican licencia Apache-2.0, pero no se confirma que todo el repositorio use esa licencia.

Suposiciones (sin confirmar):
- Que usar la inferencia gestionada no tiene costo adicional.

## ¿Sirve para sus proyectos?
Sí, si sus proyectos personales usan o pueden usar NVIDIA OpenShell y necesitan instalar agentes fácilmente en Linux o macOS, sobre todo si manejan credenciales desde archivos o variables de entorno. No, si buscan una herramienta genérica para conectar cualquier API de IA sin usar OpenShell o si trabajan principalmente en Windows sin WSL2.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
