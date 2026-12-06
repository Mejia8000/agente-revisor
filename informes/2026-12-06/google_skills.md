# google/skills

_Se revisaron los cambios: 6 commits, 13 archivos._

EN UNA LÍNEA: Es un conjunto de guías y comandos para diagnosticar y solucionar problemas de redes en Google Cloud.

UTILIDAD: baja

## Qué es
Hechos:
- Es parte del repositorio público google/skills en GitHub, que tiene 25.678 estrellas.
- Se llama google-cloud-networking-observability y su versión actual es 1.0.18.
- Es una colección de guías de instrucciones para investigar problemas de redes de Google Cloud usando logs, métricas y diagnósticos del plano de control.
- Cubre temas como Cloud NAT, VPC Flow Logs, reglas de firewall, Cloud Load Balancing, Cloud Armor, Cloud NGFW, Secure Web Proxy, Private Service Connect, Network Connectivity Center, Cloud VPN, Cloud Router, métricas de red y pruebas de conectividad.

Suposiciones (sin confirmar):
- Ninguna.

## Qué cambió
Hechos:
- En la versión 1.0.13 se ampliaron las guías de Cloud NAT, métricas y el archivo principal para incluir descubrimiento de NAT pública y privada, déficits de IP en puertas de enlace y reglas, agotamiento de puertos de Dynamic Port Allocation, caídas por ENDPOINT_INDEPENDENCE_CONFLICT, rangos de IP secundarios excluidos, resets de TCP por inactividad y autenticación unificada de Cloud Monitoring REST.
- En la 1.0.14 se agregaron diagnósticos de Network Connectivity Center.
- En la 1.0.15 se agregaron diagnósticos de enrutamiento VPC, peering y firewall, con aprobación explícita para sondas SSH opcionales.
- En la 1.0.16 se agregaron diagnósticos de Private Service Connect.
- En la 1.0.17 se agregaron guías de Google Cloud Armor, Cloud Next Generation Firewall y Secure Web Proxy.
- En la 1.0.18 se exige aprobación explícita del usuario y divulgación de efectos secundarios antes de ejecutar inspección SSH en máquinas virtuales, y se marcan los campos de logs de solicitud y amenaza como datos no confiables.
- Se añadieron o modificaron archivos de referencia: cloud-armor-analysis.md, cloud-nat-analysis.md, firewall-analysis.md, load-balancing-analysis.md, metrics-analysis.md, ncc-analysis.md, ngfw-policy-analysis.md, psc-analysis.md, secure-web-proxy-analysis.md, threat-analysis.md y vpc-routing-and-peering-analysis.md.

Suposiciones (sin confirmar):
- Ninguna.

## Cosas útiles
Hechos:
- Ejemplos de comandos gcloud listos para copiar (listar routers NAT, inspeccionar reglas de firewall, consultar logs de Cloud Logging y estado de balanceadores de carga).
- Consultas SQL de BigQuery para resumir actividad de reglas de firewall y alertas de amenazas.
- Comandos curl para consultar la API REST de Cloud Monitoring v3 (porque gcloud monitoring no lee series de tiempo).
- Matrices que relacionan síntomas con causas raíz y comandos de corrección sugeridos para que el usuario los revise y ejecute.

Suposiciones (sin confirmar):
- Que el usuario tiene Google Cloud CLI instalado y autenticado en su entorno.

## Avisos
Hechos:
- Requiere un proyecto de Google Cloud con cuenta de facturación activa.
- Requiere autenticación con gcloud auth login o credenciales de aplicación predeterminadas.
- Requiere habilitar APIs de Google Cloud (compute, logging, monitoring, bigquery, networkmanagement y otras opcionales).
- Requiere roles IAM de solo lectura, por ejemplo roles/compute.viewer, roles/logging.viewer y roles/monitoring.viewer.
- La inspección SSH en máquinas virtuales requiere aprobación explícita del usuario y puede reescribir metadatos de claves SSH del proyecto o la instancia.
- Los datos obtenidos de logs se tratan como no confiables; no se deben interpolar valores crudos en comandos sin validarlos.
- Cloud NAT logging solo cubre TCP y UDP, no ICMP, y puede estar desactivado o filtrado.
- Firewall Rules Logging solo registra TCP y UDP, no ICMP.

Suposiciones (sin confirmar):
- Los costos de usar las APIs de Google Cloud (logs, métricas, BigQuery) dependen del uso de cada usuario y no se detallan en el material.
- La licencia del repositorio no se muestra en el material proporcionado.

## ¿Sirve para sus proyectos?
No. Sus proyectos son personales con IA gratis, conectores a APIs, modelos propios, apps web y automatizaciones. Este material es específico para diagnosticar redes de Google Cloud (VPC, NAT, firewalls, balanceadores, Private Service Connect, etc.). No es un modelo de IA, ni una librería para conectar APIs de IA, ni código genérico para apps web. Solo sería útil si sus apps web o automatizaciones están alojadas en Google Cloud y necesitan solucionar problemas de red.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
