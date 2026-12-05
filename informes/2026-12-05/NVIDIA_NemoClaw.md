# NVIDIA/NemoClaw

_Se revisaron los cambios: 2 commits, 32 archivos._

EN UNA LÍNEA:
Actualización v0.0.146 de NemoClaw enfocada en evitar pérdidas de datos al actualizar entornos seguros (sandboxes), resolver conflictos de red y reforzar la seguridad en copias de respaldo.

UTILIDAD:
Baja

## Qué es
Es una herramienta de NVIDIA para ejecutar y aislar agentes de inteligencia artificial (como Hermes, LangChain Deep Agents y OpenClaw) dentro de entornos seguros y cerrados (sandboxes) usando la plataforma NVIDIA OpenShell e inferencia gestionada.

## Qué cambió
- **Protección antes de borrar contenedores:** En procesos de actualización o reconstrucción, el sistema ahora detecta si hay conflictos en las políticas de red antiguas (como dos rutas al mismo puerto con configuraciones TLS distintas) antes de eliminar el sandbox. Si detecta el problema, detiene el proceso y te indica qué reglas retirar.
- **Recuperación tras cortes o fallos:** Si una reconstrucción se interrumpe después de haber eliminado el contenedor, conserva la copia de respaldo y permite reanudar el proceso con el comando `rebuild --yes`, evitando que se pierda la información.
- **Validación de respaldos en OpenClaw:** Ahora revisa minuciosamente los archivos de respaldo antes de descomprimirlos (bloqueando enlaces duros que apunten a carpetas superiores o inferiores) y prepara los archivos en una zona temporal antes de publicarlos.
- **Monitoreo de Ollama más estricto:** El proxy para Ollama ahora marca el servicio como no funcional si el motor de Ollama de fondo no responde, aunque el proxy siga encendido.
- **Registro de rutas en Hermes:** Permite registrar cómo se enrutan las decisiones en Switchyard, omitiendo de forma estricta los mensajes (*prompts*), respuestas, razonamientos privados y credenciales.
- **Gestión de hilos bloqueados:** Se documentó cómo reiniciar sandboxes de Deep Agents para liberar sesiones bloqueadas sin perder archivos ni credenciales.
- **Seguridad en dependencias:** Se actualizaron paquetes del sistema base (Debian, OpenSSL) y librerías clave (`tar` 8.1.0, `cross-spawn` y `ws`).

## Cosas útiles
- **Lógica de verificación de salud para Ollama:** El repositorio incluye validaciones prácticas para comprobar que una instancia local de Ollama esté respondiendo de verdad detrás de un proxy.
- **Patrones de código seguro para archivos:** En los archivos de TypeScript (`src/lib/actions/sandbox/`) hay ejemplos útiles de cómo validar ficheros comprimidos antes de restaurarlos para evitar que sobreescriban rutas del sistema operativo.
- *Nota:* El proyecto no regala saldo de APIs ni incluye modelos de IA propios descargables; es un gestor de infraestructura.

## Avisos
- **Licencia:** Código abierto bajo licencia Apache-2.0.
- **Requisitos técnicos:** Depende del entorno Docker y de la plataforma NVIDIA OpenShell para funcionar.
- **Costos:** El software es gratuito, pero el uso de servicios de inferencia gestionada de NVIDIA o APIs comerciales asociadas puede tener costo (sin confirmar, depende de la cuenta y proveedor que vincules).
- **Riesgo en migraciones:** Si tienes reglas de red manuales muy viejas, el sistema puede rechazar la actualización hasta que elimines manualmente las reglas conflictivas con el comando `policy remove`.

## ¿Sirve para sus proyectos?
No. Para proyectos personales independientes con modelos propios, conectores a APIs gratuitas, automatizaciones simples y aplicaciones web, este proyecto introduce una capa de complejidad técnica y dependencias (como NVIDIA OpenShell) que no necesitas. Es mucho más sencillo conectar tus scripts y páginas web directamente a las APIs o a Ollama sin montar esta infraestructura de contenedores aislados.
