# google/skills

_Se revisaron los cambios: 5 commits, 32 archivos._

EN UNA LÍNEA: El repositorio google/skills contiene guías y plantillas para configurar y optimizar servicios de Google Cloud como BigQuery, máquinas virtuales y Kubernetes (GKE), con énfasis en automatización y control de costos.

UTILIDAD: media

## Qué es
Es un repositorio público de Google llamado "skills". Contiene "habilidades" (skills): guías, instrucciones y plantillas para que agentes de IA o personas configuren y optimicen productos de Google Cloud. Incluye temas como BigQuery (análisis de datos), Compute Engine (máquinas virtuales), GKE (Kubernetes de Google) y actualizaciones de clústeres. Tiene más de 25 mil estrellas en GitHub.

## Qué cambió
Se revisaron los últimos 5 cambios registrados. Entre los hechos destacan:
- bigquery-optimización pasó a la versión 1.1.2. Ahora incluye optimización de sentencias MERGE, más roles de IAM detallados y reglas de particionamiento y agrupamiento de tablas.
- compute-vm-creation pasó a la versión 1.1.0. Agrega soporte para procesadores Google Axion Arm64 (N4A, C4A), máquinas bare metal, discos Hyperdisk y ejemplos de comandos gcloud.
- gke-compute-classes pasó a la versión 1.1.0. Agrega sandboxing con gVisor y microVM, plantillas YAML para agentes de IA, y scripts de monitoreo de falta de capacidad (stockouts).
- gke-upgrades pasó a la versión 1.1.2. Mejora los runbooks de actualización de clústeres GKE y la gestión de ventanas de mantenimiento.
- Se modificó index.json, pero el material no detalla su contenido.

## Cosas útiles
- Plantillas YAML de ejemplo para GKE ComputeClasses (sandbox gVisor, microVM, Arm64 Axion, reservas zonales balanceadas). Algunos archivos dicen "EXAMPLE TEMPLATE - DO NOT DEPLOY" (no desplegar directamente).
- Scripts bash listos para reutilizar: monitor-hard-stockouts.sh, trace-pod-scaleup.sh, verify-minimum-capacity.sh. Requieren herramientas como jq, kubectl y gcloud.
- Ejemplos de comandos gcloud y kubectl para crear máquinas virtuales y gestionar clústeres GKE.
- Reglas y plantillas SQL para optimizar consultas y costos en BigQuery (particionamiento, agrupamiento, índices de búsqueda).
- Runbooks (procedimientos paso a paso) para actualizar clústeres GKE de forma segura, incluyendo copia de seguridad y restauración de presupuestos de interrupción (PDB).

## Avisos
- Requiere una cuenta de Google Cloud con facturación activa para usar la mayoría de los servicios mencionados (BigQuery, Compute Engine, GKE). Esto puede generar costos.
- El nivel gratuito (Free Tier) de Google Cloud cubre solo una máquina e2-micro no interrumpible al mes en regiones específicas (us-west1, us-central1, us-east1); otros usos se facturan normalmente.
- Muchos ejemplos son de configuración de infraestructura, no modelos de IA ni conectores listos para usar sin costo.
- Algunas versiones de GKE requieren versiones mínimas específicas (por ejemplo, 1.36.4 o 1.37) para usar ciertas funciones nuevas.
- Se necesitan conocimientos de IAM, redes, YAML, gcloud y kubectl.
- No se muestra el archivo de licencia del repositorio en el material, por lo que no se puede confirmar bajo qué licencia se distribuye (sin confirmar).
- Se asume que el usuario ya tiene un proyecto en Google Cloud (sin confirmar).

## ¿Sirve para sus proyectos?
Sí, pero con condiciones. Es útil si sus proyectos personales, apps web o automatizaciones usan o planean usar Google Cloud y pueden asumir posibles costos o calificar al nivel gratuito limitado. No es una herramienta de IA completamente ajena a Google Cloud ni gratuita sin restricciones, porque depende de servicios de Google Cloud que suelen cobrarse. Si busca conectores a APIs o modelos propios sin usar Google Cloud, este repositorio no aplica directamente.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
