# google/ax

_Se revisaron los cambios: 1 commits, 6 archivos._

EN UNA LÍNEA: Google AX redujo los permisos necesarios en Kubernetes al eliminar un rol que ya no usaba para leer secretos del sistema.

UTILIDAD: Baja

## Qué es
Agent Executor (AX) es una plataforma de código abierto de Google diseñada para coordinar y ejecutar flujos de trabajo de agentes de inteligencia artificial en entornos avanzados de servidores (específicamente en clústeres de Kubernetes).

## Qué cambió
* Se eliminó un permiso global de Kubernetes (`ClusterRole` y `ClusterRoleBinding`) que permitía al servidor de AX consultar todos los secretos del sistema.
* Se limpió el código en Go que generaba, aplicaba y borraba ese permiso durante la instalación y desinstalación.
* Se actualizó la guía de instalación: ya no exige permisos de administrador total del clúster (`Cluster-admin`), sino permisos más limitados y específicos.

## Cosas útiles
* No incluye modelos de IA, APIs gratuitas ni funciones reutilizables para proyectos cotidianos (el cambio son ajustes de configuración para servidores Kubernetes).

## Avisos
* **Requisitos:** Requiere una infraestructura pesada y compleja de Kubernetes (como Google Kubernetes Engine / GKE), almacenamiento PostgreSQL (10 GiB) y herramientas adicionales del sistema como gVisor y Agent Substrate.
* **Costos:** Mantener este tipo de clústeres en la nube generalmente implica costos mensuales de servidores.
* **Licencia:** Es de código abierto, pero el tipo de licencia específica no aparece en este cambio (sin confirmar).
* **Riesgos:** Manejar configuraciones de Kubernetes requiere conocimientos avanzados de administración de sistemas.

## ¿Sirve para sus proyectos?
No. Es una herramienta orientada a grandes infraestructuras en la nube basadas en Kubernetes. Para proyectos personales con APIs gratuitas, modelos locales propios, páginas web y automatizaciones sencillas, añade una complejidad técnica enorme y costos de infraestructura innecesarios.
