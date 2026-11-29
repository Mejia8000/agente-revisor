# google/ax

_Se revisaron los cambios: 1 commits, 1 archivos._

EN UNA LÍNEA: Limpieza y simplificación del archivo de instrucciones internas de desarrollo (`AGENTS.md`) del orquestador de agentes de Google.

UTILIDAD: Baja

## Qué es
Es Agent Executor (AX), una plataforma de código abierto de Google para orquestar y ejecutar tareas de agentes de inteligencia artificial dentro de entornos aislados y seguros (*sandboxes*), diseñada con la arquitectura y conceptos de Kubernetes sobre un sistema llamado *Agent Substrate*.

## Qué cambió
En este cambio no se modificó el funcionamiento ni el código del programa:
- Se limpió y resumió el archivo de documentación para colaboradores y asistentes de código (`AGENTS.md`).
- Se recortó la explicación del árbol de carpetas del proyecto.
- Se sintetizaron los pasos de compilación, ejecución de pruebas con Go y las reglas para hacer cambios en el código (como la validación de archivos de definición `.proto` y licencias).

## Cosas útiles
- No se agregaron modelos de IA, APIs gratuitas ni ejemplos prácticos reutilizables en este cambio. Solo contiene instrucciones de mantenimiento interno en lenguaje Go.

## Avisos
- **Requisitos técnicos:** Requiere conocimientos avanzados de Go, contenedores y Kubernetes (menciona el uso de *Kind* para entornos locales y la plataforma *Substrate*).
- **Almacenamiento:** Utiliza bases de datos PostgreSQL o almacenamiento en memoria.
- **Licencia:** El documento recuerda que el código debe incluir la cabecera de licencia Apache-2.0.

## ¿Sirve para sus proyectos?
No. Esta herramienta está pensada como infraestructura avanzada para empresas o sistemas complejos que necesitan aislar agentes en Kubernetes. Para proyectos personales, automatizaciones simples o aplicaciones web con APIs gratuitas, resulta excesivamente compleja e innecesaria.
