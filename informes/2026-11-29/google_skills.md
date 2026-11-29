# google/skills

_Se revisaron los cambios: 1 commits, 3 archivos._

EN UNA LÍNEA: Una guía de Google Cloud para que agentes de IA diagnostiquen problemas de redes y balanceadores de carga usando logs y métricas.

UTILIDAD: baja

## Qué es
Hechos:
- Es una "skill" del repositorio google/skills, que tiene 25 265 estrellas.
- Se llama google-cloud-networking-observability y su versión pasó de 1.0.8 a 1.0.9.
- Sirve para investigar problemas de red en Google Cloud: balanceadores de carga, registros de flujo VPC, Cloud NAT, firewalls, registros de amenazas, VPN y pruebas de conectividad.
- No sirve para administrar máquinas virtuales de forma genérica ni para tareas que no sean observabilidad de red.
- Incluye instrucciones para usar BigQuery, Cloud Logging y Cloud Monitoring de forma de solo lectura.

## Qué cambió
Hechos:
- Se actualizó el archivo SKILL.md de la skill.
- Se cambió la versión de 1.0.8 a 1.0.9.
- Se amplió la descripción para incluir Cloud Load Balancing y diagnósticos del plano de control.
- Se agregó una guía nueva llamada references/load-balancing-analysis.md (224 líneas) para analizar errores 4xx/5xx, backends no saludables, timeouts, latencia y enrutamiento.
- Se ajustaron reglas de consulta: preferir BigQuery para volumen y no consultar fuentes secundarias si la respuesta ya es concluyente.
- Se agregaron roles opcionales de Google Cloud (por ejemplo, run.viewer y compute.osLogin).
- Se modificó el archivo index.json, pero el material no muestra qué cambió en él.

Suposición: sin confirmar qué cambios exactos se hicieron en index.json.

## Cosas útiles
- Comandos de gcloud para listar reglas de reenvío, mapas de URL, servicios de backend, instancias y reglas de firewall.
- Comandos para revisar el estado de los backends (get-health) y los health checks.
- Consulta de BigQuery para contar errores 4xx y 5xx por tipo de error.
- Comandos de Cloud Logging para leer registros del balanceador y de health checks.
- Lista de métricas de Cloud Monitoring para distintos tipos de balanceadores de carga.
- Tabla de síntomas comunes con evidencia que revisar y causas probables.
- Enlaces a documentación oficial de Google Cloud (en inglés).
- Todo el contenido se puede leer y copiar sin costo.

## Avisos
- Requiere una cuenta de Google Cloud.
- Requiere permisos de IAM específicos (ver redes, ver logs, ver monitoreo, usar BigQuery, entre otros).
- Usar BigQuery, Cloud Logging y Cloud Monitoring puede generar costos en Google Cloud.
- Cloud Logging tiene un límite de 60 lecturas por minuto por proyecto.
- Los comandos y la documentación oficial están en inglés; no se confirma si existen versiones en español.
- La skill solo lee información; no modifica recursos a menos que el usuario lo pida (excepto pruebas de conectividad temporales que se borran después).
- No se muestra la licencia en el material revisado.

## ¿Sirve para sus proyectos?
No. Está hecha para diagnosticar redes de Google Cloud, no para proyectos personales con IA gratis, conectores gratuitos a modelos de IA, apps web genéricas ni automatizaciones sin Google Cloud. Además, los servicios que usa pueden cobrarse, lo que no encaja en proyectos gratuitos.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
