# google/skills

_Se revisaron los cambios: 2 commits, 5 archivos._

EN UNA LÍNEA: Google actualizó dos guías técnicas para su nube: una para configurar operadores de Cloud y otra para resolver problemas de cargas de trabajo Pathways en GKE.
UTILIDAD: baja

## Qué es
Hechos:
- Es un repositorio público de Google llamado "skills" con 25,945 estrellas.
- Contiene guías llamadas "skills" para usar productos y tecnologías de Google.
- Dos guías cambiaron: cloud-operator-setup (versión 1.10.1) y pathways-workload (versión 1.2.0).
- cloud-operator-setup sirve para configurar y verificar un agente operador de Google Cloud dentro de una organización.
- pathways-workload sirve para diagnosticar fallos, lentitudes o cuelgues de cargas de trabajo Pathways (entrenamiento o inferencia con JAX en TPU de Google Cloud dentro de GKE).

Suposiciones:
- Ninguna.

## Qué cambió
Hechos:
- cloud-operator-setup pasó de la versión 1.10.0 a la 1.10.1.
- En la verificación inicial, ya no se debe nombrar el proyecto al consultar al agente, solo la organización.
- Se aclara que esa verificación solo confirma que el agente responde a nivel de organización, no que se tenga acceso al proyecto.
- Si el proyecto no se pudo leer por falta de permisos, se debe advertir que el operador solo inspeccionará recursos del proyecto cuando la cuenta tenga permisos de lectura.
- Se actualizó la versión en ejemplos de identificación (User-Agent y variables de entorno) a 1.10.1.
- pathways-workload pasó de la versión 1.1.1 a la 1.2.0.
- Su descripción ahora incluye casos de lentitud, recuperación de entrenamiento elástico, restablecimiento de Snapshotter en memoria, Suspend-Resume con Python colocado, errores de ALTS, rechazo de segundo cliente al proxy, métricas de latencia MXLA y una advertencia benigna.
- Se agregó un tipo de carga de trabajo llamado "Cluster Toolkit (gcluster) JobSet" a la tabla de banderas.
- Se instruye que, al entregar un plan de comandos, se usen los valores reales del usuario (proyecto, clúster, ubicación, espacio de nombres, carga de trabajo, ventana de tiempo) en lugar de placeholders genéricos.
- Se agregó referencia al escenario 14 para lentitud en múltiples rebanadas con métricas MXLA de Cloud Monitoring.
- La tabla de errores y escenarios se amplió y ahora cubre rechazo de segundo cliente, fallas de DNS, errores de ALTS en clientes fuera de Google Cloud o pods con Workload Identity de GKE, bucket de scratch faltante, y cuelgues o lentitud sin error aparente.
- Se agregó el escenario 16 sobre una advertencia benigna de "GetTopologyForDevices is not supported".
- En el escenario 1 se detallan causas comunes de fallo en recuperación elástica y Suspend-Resume.
- En el escenario 9 se explican opciones para resolver errores de ALTS.
- En el escenario 10 se diferencia entre el límite de 50 reglas de ciclo de vida de Cloud Storage y un bucket que no existe.

Suposiciones:
- Que estos cambios se hicieron porque usuarios reportaron esos problemas: sin confirmar.

## Cosas útiles
Hechos:
- Ejemplos de comandos y código reutilizables:
  - Variable de entorno CLOUDSDK_METRICS_REQUEST_ATTRIBUTION para identificar llamadas de gcloud.
  - Encabezado User-Agent para llamadas HTTP, REST o MCP directas a APIs de Google Cloud.
  - Comandos kubectl para obtener jobsets, pods, leaderworkersets y jobs.
  - Script python3 scripts/debug_workload.py con banderas como --jobset_name, --lws_name, --job_name y --pod_prefix.
  - Comandos de diagnóstico como kubectl get jobsets, svc, pods; gcloud storage buckets describe; gcloud artifacts docker tags list.
  - Variable de entorno IFRT_PROXY_USE_INSECURE_GRPC_CREDENTIALS="true" (solo en redes de confianza).
- Referencias a 16 escenarios numerados con pasos de diagnóstico.
- Tabla de métricas de Cloud Monitoring para lentitud en múltiples rebanadas (MXLA): dcn_transfer_latencies, collective_end_to_end_latencies, host_to_device_transfer_latencies y device_to_host_transfer_latencies.

Modelos, APIs o herramientas gratis:
- El material no menciona modelos, APIs ni herramientas gratuitas.

## Avisos
Hechos:
- cloud-operator-setup requiere una organización de Google Cloud y un agente operador configurado.
- La verificación inicial puede tardar de 1 a 3 minutos y es de solo lectura (no crea nada).
- pathways-workload es solo para cargas de trabajo Pathways en GKE con Cloud TPU (JobSet, PathwaysJob o LeaderWorkerSet). No sirve para cargas de trabajo GKE que no usen Pathways, ni para crear clústeres ni desplegar nuevas cargas de trabajo.
- Desactivar autenticación y cifrado con IFRT_PROXY_USE_INSECURE_GRPC_CREDENTIALS="true" solo debe usarse en redes de confianza.
- Usar hostNetwork: true expone el servidor de metadatos de la máquina virtual y la red del host; solo para pods de confianza.
- Quitar Workload Identity de un grupo de nodos elimina el aislamiento de pods y expone credenciales de la máquina virtual a todos los pods de ese grupo.
- El bucket de scratch debe existir y la cuenta de servicio necesita permisos de Cloud Storage (storage.objectUser, storage.buckets.get, storage.buckets.update).
- El material no muestra la licencia del repositorio.

Suposiciones:
- Que usar Google Cloud, GKE, TPU y Cloud Storage genera costos: sin confirmar (el material no indica precios, pero estos servicios suelen ser de pago).
- Que el repositorio tiene una licencia de código abierto: sin confirmar.

## ¿Sirve para sus proyectos?
No.
Por qué: Sus proyectos son personales con IA gratis, conectores a APIs, modelos propios, apps web y automatizaciones. Este material está enfocado en infraestructura empresarial de Google Cloud (GKE, TPU, Pathways, entrenamiento a gran escala), que generalmente requiere cuenta de Google Cloud y puede tener costos. No parece diseñado para apps web sencillas ni para uso gratuito personal sin esa infraestructura.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
