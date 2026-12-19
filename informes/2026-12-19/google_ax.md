# google/ax

_Se revisaron los cambios: 4 commits, 25 archivos._

EN UNA LÍNEA:
Google actualizó la plataforma de agentes AX con cambios obligatorios en los nombres de su API y mejoras para iniciar entornos locales de Kubernetes más rápido.

UTILIDAD:
Baja

## Qué es
Agent Executor (AX) es una plataforma de Google (de código abierto) diseñada para orquestar y ejecutar agentes de inteligencia artificial dentro de entornos aislados y seguros usando contenedores y Kubernetes.

## Qué cambió
* **Cambios incompatibles en la API (gRPC):**
  * La función `Send` ahora se llama `SendEvents` y usa la estructura `SendEventsRequest`.
  * La función `Cancel` ahora se llama `CancelSession` y usa `CancelSessionRequest`.
* **Inicio más rápido en pruebas locales:** Se creó un script (`build-local-node-image.sh`) y el comando `make local-node-image`. Esto permite empaquetar de antemano las imágenes pesadas (base de datos Postgres, componentes de AX y el sistema de aislamiento gVisor) dentro del nodo de pruebas local (Kind) para no descargarlas cada vez. Se añadió el parámetro `--node-image` a la herramienta de consola.
* **Ajustes en despliegues:** Se actualizó la configuración para reconocer la imagen de contenedor `AX_UNIHARNESS_IMAGE`.
* **Ejemplos actualizados:** El ejemplo de verificación fijó por defecto el modelo `Gemini 4 Hydrogen (Low)` (*sin confirmar*: parece ser una referencia interna a modelos tipo Flash de Gemini) y permite cambiarlo mediante una variable.
* **Aviso de arquitectura:** Se agregaron notas de advertencia en el código fuente indicando que el módulo `internal/uniharness` es temporal y será reemplazado pronto.

## Cosas útiles
* **Ejemplo de cliente en Go:** En `examples/agent/main.go` se muestra cómo enviar mensajes y recibir eventos de un agente usando la nueva API `SendEvents`.
* **Automatización de plantillas:** En `examples/verifier/run.sh` hay un ejemplo en Python y Bash para inyectar configuraciones de modelos y tareas en archivos YAML.

## Avisos
* **Rompe compatibilidad:** Cualquier código o cliente que utilizara las llamadas anteriores `Send` o `Cancel` dejará de funcionar hasta que se actualice a `SendEvents` y `CancelSession`.
* **Requisitos técnicos muy altos:** Requiere conocimientos avanzados de Kubernetes, Kind, Docker o Podman y sistemas de aislamiento como gVisor.
* **Componentes inestables:** El código fuente advierte que partes del sistema de ejecución de agentes se van a reemplazar pronto.
* **Licencia:** Apache 2.0 (código abierto).
* **Costos:** Aunque la herramienta es gratis, los modelos que ejecutes (como Gemini) están sujetos a las cuotas y tarifas de sus respectivas APIs.

## ¿Sirve para sus proyectos?
**No.**
Es una plataforma orientada a infraestructura pesada y aislamiento a nivel de clúster de servidores (Kubernetes). Para proyectos personales, aplicaciones web sencillas o automatizaciones con APIs gratuitas, esta herramienta añade una complejidad innecesaria. Es mucho más rápido, barato y sencillo llamar a las APIs de IA directamente con código simple (en Python, JavaScript o Go) sin necesidad de levantar clústeres ni contenedores especiales.
