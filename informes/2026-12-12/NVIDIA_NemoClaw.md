# NVIDIA/NemoClaw

_Se revisaron los cambios: 8 commits, 56 archivos._

EN UNA LÍNEA: Actualización que mejora la compatibilidad con Podman en Windows, refuerza la integridad del estado en los despliegues y cambia el modelo de ejemplo para RTX Spark a Qwen3.6.

UTILIDAD: Baja

## Qué es
Es una plataforma técnica de NVIDIA para desplegar y ejecutar agentes de inteligencia artificial (como Hermes, OpenClaw o Deep Agents) dentro de entornos aislados y seguros (contenedores gestionados con OpenShell) sobre Kubernetes, Docker o Podman.

## Qué cambió
* **Correcciones en Podman (especialmente Windows):** Se solucionó la comunicación a través de tuberías del sistema ("named pipes") en Windows y se corrigieron las rutas de almacenamiento para que no fallen las migraciones de datos ni la recuperación de entornos previos.
* **Cambio de modelo en ejemplos de RTX Spark:** Se reemplazó el modelo de ejemplo Nemotron (120B) por `nvidia/Qwen3.6-35B-A3B-NVFP4` en las plantillas para máquinas RTX Spark con WSL2. Esto reduce el presupuesto de memoria requerido a 32 GiB de GPU y 28 GiB de reserva del host.
* **Mayor control del estado (SDK):** Antes de aplicar cambios en la infraestructura, la herramienta ahora comprueba rigurosamente que el archivo de estado (`terraform.tfstate`) contenga todos los recursos del despliegue anterior para evitar desajustes o conflictos.
* **Documentación para múltiples equipos (tenancy):** Se agregó una guía detallada para compartir clústeres de Kubernetes u OpenShift entre distintos equipos de trabajo de forma aislada.
* **Seguridad y mantenimiento:** Se actualizaron componentes base del sistema operativo (librerías `glibc` y `dbus` en Ubuntu) en las imágenes de contenedor para corregir fallos de seguridad, y se optimizaron pruebas automatizadas.

## Cosas útiles
* **Referencia de modelo de IA:** Hace referencia al modelo `nvidia/Qwen3.6-35B-A3B-NVFP4` (descargable desde Hugging Face), optimizado con cuantización para inferencia local.
* **Plantillas de configuración:** Si usas vLLM, incluye configuraciones de ejemplo en YAML sobre cómo definir parámetros de memoria, límites de contexto y analizadores de herramientas (`qwen3_coder`).

## Avisos
* **Hardware elevado:** Aunque el nuevo modelo de ejemplo es más pequeño que el anterior, sigue necesitando al menos 60 GiB de memoria visible en el sistema (32 GiB de GPU + 28 GiB de reserva del sistema operativo).
* **Fase de pruebas:** El propio código documenta que el despliegue en vivo y el consumo real de memoria de este modelo en equipos RTX Spark bajo WSL2 están pendientes de validación en hardware real (sin confirmar).
* **Dependencias:** Está pensado para operar junto a OpenTofu, Kubernetes o demonios de Docker/Podman locales.

## ¿Sirve para sus proyectos?
No.

**Por qué:** Tus proyectos son aplicaciones web, automatizaciones y conectores a APIs gratuitas o modelos propios ligeros. NemoClaw es una herramienta de orquestación de nivel empresarial diseñada para montar infraestructura pesada sobre clústeres o servidores con tarjetas gráficas profesionales de alta memoria. Implementarlo en proyectos personales añadiría una capa de complejidad técnica innecesaria sin aportar ventajas para el uso de APIs gratuitas estándar.
