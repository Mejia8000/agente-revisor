# google/skills

_Se revisaron los cambios: 6 commits, 16 archivos._

EN UNA LÍNEA: El repositorio google/skills actualizó varias habilidades para Google Cloud (Apigee, GKE, TPU y Cloud Storage) con nuevos scripts, métricas y configuraciones de red.

UTILIDAD: baja

## Qué es
Hecho: es un repositorio público de Google llamado "skills" con 26.184 estrellas que contiene "Agent Skills for Google products and technologies" (habilidades de agente para productos y tecnologías de Google).
Hecho: incluye guías, scripts y archivos YAML para usar Apigee, GKE, Cloud Storage, Application Design Center y otros servicios de Google Cloud.
Suposición: que todos los cambios mostrados ya están disponibles para usar — sin confirmar (el material solo muestra una lista de commits).

## Qué cambió
Hechos extraídos del material:
- Apigee agent gateway governance: pasó de versión 1.0.5 a 1.0.6. Se aclararon dos modos (prod y dev), se actualizaron requisitos de gcloud (versión 588.0.0 o superior) y se agregaron detalles de despliegue, redes y verificación.
- Application Design Center design-deploy: pasó de versión 1.0.2 a 1.0.3. Se agregaron plantillas de comandos gcloud para asignar roles a nivel de proyecto y a una cuenta de servicio específica, y se cambió el nombre de una cuenta de servicio de Google (de gcp-sa-adc a gcp-sa-designcenter).
- GKE AI troubleshooting TPU performance degradation: pasó de versión 1.0.4 a 1.1.0. Se agregaron métricas de energía y throttling de núcleo de TPU, se cambió la versión mínima de GKE de 1.36.0-gke.4681000 a 1.36.4-gke.1247000 y se agregaron consultas PromQL y referencias a monitoreo de TPU.
- GKE golden path: pasó de versión 1.1.2 a 1.1.3. Se actualizó la configuración de red privada (se quitaron campos antiguos y se usaron los nuevos de controlPlaneEndpointsConfig), se quitó Parallelstore de los controladores de almacenamiento y se aclaró que maxPodsPerNode es automático en Autopilot.
- GKE inference: pasó de versión 1.0.4 a 1.0.5. El ejemplo de modelo cambió de gemma-2-9b-it a google/gemma-4-E4B-it, se corrigió la memoria de NVIDIA B200 de 192 GB a 180 GB y se cambió el escalado automático de tipo Pods a tipo External.
- GKE manifest generation: pasó de versión 1.0.3 a 1.0.4. Se aclararon reglas de recursos para Autopilot, se cambió healthz por health en ejemplos de inferencia y se cambió get_document por get_documents.
- GKE multitenancy: pasó de versión 1.0.3 a 1.0.4. Se actualizó la política de red para permitir DNS (kube-dns, Cloud DNS y NodeLocal DNSCache) con puertos TCP y UDP 53.
- GKE networking: pasó de versión 1.0.2 a 1.0.3. Se actualizó la tabla de valores de ruta dorada para usar los nuevos campos de red privada y endpoints de control plane.
- Google Cloud Storage basics: pasó de versión 1.1.2 a 1.1.4. Se agregó una referencia a una habilidad avanzada llamada google-cloud-storage-rapid-bucket-architect para diseños de Rapid Bucket.

Suposiciones (sin confirmar):
- Que los nuevos nombres de campos de GKE funcionan en todas las versiones mencionadas — sin confirmar.
- Que el cambio de cuenta de servicio de Google no afecta a usuarios existentes — sin confirmar.

## Cosas útiles
Scripts y herramientas que se pueden reutilizar (todos del repositorio):
- scripts/deploy_proxy.sh: despliega el proxy de Apigee.
- scripts/ensure_apigee_environment.sh: crea entorno y grupo de entorno en Apigee.
- scripts/ensure_gateway_connectivity.sh: conecta la puerta de enlace a la red privada (VPC).
- scripts/compile_check.py: revisa la plantilla de Apigee sin necesidad de una organización de Google Cloud.
- scripts/read_debug_session.sh: lee sesiones de depuración de Apigee.
- scripts/assess_integration.sh: revisa el estado de la integración (solo lectura).
- scripts/ensure_vector_search.sh y scripts/teardown_vector_search.sh: crean y detienen recursos de búsqueda vectorial.
- gcloud (versión 588.0.0 o superior), google-cloud-aiplatform, google-adk, kubectl y curl/REST.
Ejemplos de código reutilizables:
- Archivos YAML de Apigee: authz-extension.example.yaml y authz-policy.example.yaml.
- Consultas PromQL para métricas de TPU (energía, throttling).
- Manifiestos de Kubernetes: NetworkPolicy para múltiples inquilinos, HPA para inferencia, manifiestos de GKE golden path.
APIs y servicios mencionados: Apigee, Agent Gateway, Cloud Storage, GKE, ML Diagnostics, Compute Engine.
Costo del repositorio: es público y algunos archivos mencionan licencia Apache-2.0 (gratis para leer y reutilizar según esa licencia).

## Avisos
Requisitos:
- Cuenta de Google Cloud con proyecto, facturación habilitada, credenciales e IAM.
- gcloud SDK versión 588.0.0 o superior para algunas funciones de Apigee.
- Para Apigee: entorno dedicado, grupo de entorno (envgroup), nombre de host, cuentas de servicio y redes privadas (VPC, subred, DNS).
Costos:
- Varios scripts crean recursos que se cobran (entorno de Apigee, envgroup, búsqueda vectorial).
- La búsqueda vectorial cobra continuamente por nodo-hora; solo el script teardown detiene el cobro.
Límites y riesgos:
- La caché semántica tiene un problema conocido: usa solo el texto del prompt como clave, por lo que diferentes usuarios o modelos pueden recibir la misma respuesta vacía o equivocada.
- El control de tokens (enforcement) rechaza con error 429 solo después de que el turno que se pasa del límite ya terminó.
- Cambiar la red de la puerta de enlace (egress) es irreversible y afecta el tráfico que ya está corriendo.
- En Apigee no se puede probar con curl porque el host es interno y espera un JWT de IAP de la puerta de enlace.
- Las rutas de AuthzPolicy requieren el número del proyecto, no el ID del proyecto.
- Algunos cambios de red en GKE requieren revisar si el clúster usa Autopilot o Standard.

## ¿Sirve para sus proyectos?
No. Los proyectos del usuario son personales con IA gratis, conectores a APIs, modelos propios, apps web y automatizaciones. Este material está orientado a Google Cloud empresarial (Apigee, GKE, TPU, Cloud Storage avanzado) y requiere cuenta de GCP, facturación y recursos de pago. Solo sería útil si ya usan Google Cloud y necesitan conectores a sus APIs o automatizaciones dentro de esa plataforma.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
