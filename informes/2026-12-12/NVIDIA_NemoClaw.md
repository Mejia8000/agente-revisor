# NVIDIA/NemoClaw

_Se revisaron los cambios: 3 commits, 43 archivos._

EN UNA LÍNEA: NVIDIA NemoClaw mejora la integración de pasarelas externas en Kubernetes para producción y limita la publicación de imágenes de agentes a un catálogo oficial.

UTILIDAD: Baja

## Qué es
NVIDIA NemoClaw es una herramienta de infraestructura orientada a ejecutar y desplegar agentes de inteligencia artificial (como Hermes o agentes basados en LangChain) de forma aislada dentro de contenedores seguros y pasarelas de ejecución (OpenShell) sobre Kubernetes, Docker y otras plataformas.

## Qué cambió
- **Soporte probado para pasarela externa en Kubernetes**: Se añadió una prueba completa de integración (*e2e* en `kind`) donde NemoClaw se conecta a una pasarela OpenShell ya instalada externamente mediante TLS y autenticación por token OIDC, sin requerir permisos directos de administración del clúster de Kubernetes.
- **Ejemplos y configuración de producción**: Se incluyeron plantillas de Helm, archivos de configuración de alta disponibilidad (con PostgreSQL y múltiples réplicas), presupuestos de disrupción (`PodDisruptionBudget`), métricas (`PodMonitor`) y opciones para cert-manager y Gateway API.
- **Despliegue local con Docker Compose**: La documentación ahora detalla cómo levantar una pasarela OpenShell externa fija usando Docker Compose en Linux para pruebas locales.
- **Limitación en imágenes públicas publicadas**: El proceso de entrega (CI/CD) ahora solo empaqueta y publica 7 imágenes públicas oficiales (`deepagents`, `hermes`, `openclaw`, `vllm`, `ollama`, `llama-cpp` y `ollama-proxy`). Se excluyó formalmente el empaquetado de `claude` debido a restricciones de licencia del software propietario de Anthropic (Claude Code CLI).
- **Paralelización de pruebas**: El flujo de integración continua ahora ejecuta cada caso de prueba en `kind` en su propio contenedor/trabajo independiente.

## Cosas útiles
- **Ejemplo de Docker Compose para OpenShell**: Documenta la configuración exacta para arrancar localmente la pasarela de OpenShell por si se desea usar como entorno de ejecución de agentes en máquinas Linux.
- **Manifiestos y valores de Kubernetes**: Plantillas listas para configurar servicios gRPC protegidos con mTLS/TLS, cert-manager y políticas de ingress mediante Gateway API o rutas de OpenShift.

## Avisos
- **Requisitos de infraestructura pesados**: Requiere Kubernetes (o kind/k3d), certificados TLS, proveedores OIDC y potencialmente bases de datos PostgreSQL para configuraciones de producción.
- **Restricción legal de Claude**: La imagen para el agente `claude` no se distribuye públicamente por temas de propiedad intelectual de Anthropic; si se desea usar, debe compilarse localmente.
- **Fallo de borrado en fallos abruptos**: Si un pod réplica de la pasarela se apaga mientras creaba un sandbox, OpenShell 0.1.12 deja el recurso bloqueado y `nemoclaw destroy` falla al intentar limpiarlo.

## ¿Sirve para sus proyectos?
No. Está diseñado para infraestructura empresarial y clústeres de Kubernetes complejos (gestión de redes, TLS, OIDC y orquestación pesada). Para proyectos personales con APIs gratuitas, apps web ligeras o automatizaciones simples, introduce una complejidad excesiva e innecesaria frente a librerías estándar o contenedores Docker convencionales.
