# google/skills

_Se revisaron los cambios: 1 commits, 11 archivos._

EN UNA LÍNEA: Google agregó dos guías de diagnóstico para Google Cloud Integration Connectors: una sobre redes, Private Service Connect y DNS, y otra sobre autenticación, esquemas, eventos y facturación.

UTILIDAD: media

## Qué es
- El repositorio `google/skills` tiene 25 784 estrellas y se describe como "Agent Skills for Google products and technologies".
- En el último cambio se agregaron dos skills nuevas en la carpeta `skills/cloud/`:
  1. `integration-connectors-network-troubleshooting` (versión 1.0.0): guía para diagnosticar fallas de red, Private Service Connect, balanceadores de carga, firewalls y Cloud DNS en Google Cloud Integration Connectors.
  2. `integration-connectors-troubleshooting` (versión 1.0.0): guía para diagnosticar fallas de conexión (estado ERROR, AUTHORIZATION_REQUIRED, errores 403 o 429, refresco de esquemas, eventos y cargos por nodos).
- Cada skill incluye archivos de referencia con comandos, tablas de errores y pasos de diagnóstico.
- Se modificaron `README.md` e `index.json` para registrar los nuevos skills.

## Qué cambió
- Se agregaron los dos skills y sus archivos de referencia (atribución, arquitectura, pruebas de conectividad y DNS, autenticación e IAM, esquema y eventing, escalado, logs y facturación).
- Se actualizaron `README.md` e `index.json`.

## Cosas útiles
- Comandos de ejemplo para copiar y adaptar: `curl` para consultar conexiones (`connections.get?view=FULL`), configuración regional, adjuntos de endpoint y zonas DNS; `gcloud` para reglas de firewall, adjuntos de servicio, balanceadores, routers, Cloud DNS, Cloud SQL y pruebas de conectividad.
- Tablas de códigos de error (por ejemplo, CData 10001 a 10005) con su significado.
- Plantilla para enviar un reporte a Cloud Customer Care.
- APIs mencionadas: Google Cloud Integration Connectors API (v1 y v2), Network Management, Cloud DNS, Cloud SQL, Secret Manager.
- Herramientas gratuitas de descarga: `curl` y Google Cloud CLI (`gcloud`).

## Avisos
- Requisitos: se necesita una cuenta de Google Cloud con facturación activa, instalar `curl` y `gcloud CLI`, y tener ciertos roles de IAM (por ejemplo, `connectors.viewer`, `compute.networkViewer`, `dns.reader`, `cloudsql.viewer`, `logging.viewer`).
- Costos: las conexiones activas de Integration Connectors se cobran por nodo-hora después de cualquier nivel gratuito; suspender una conexión detiene el cobro sin borrarla.
- Límites: no existe el comando `gcloud connectors`; se debe usar la API REST de `connectors.googleapis.com`. Algunos comandos modifican el proyecto y el material pide pedir confirmación al usuario antes de ejecutarlos.
- Licencia: no se menciona la licencia en el material revisado (sin confirmar).
- Riesgos: cambiar el modo de IP de salida de `STATIC_IP` a `AUTO_IP` libera las direcciones IP estáticas de forma permanente. El parámetro `--allowed-psc-projects` en Cloud SQL sobrescribe toda la lista de proyectos permitidos y puede quitar acceso a otros consumidores.
- Atribución: si se ejecutan los comandos directamente en la terminal, el material exige agregar una etiqueta de identificación (`User-Agent` o variable de entorno); no se debe poner esa etiqueta en scripts ni código que se le entregue al usuario.

## ¿Sirve para sus proyectos?
No. Está hecho para Google Cloud Integration Connectors, que es un servicio de pago (cobra por nodo-hora) y no trata sobre modelos de IA propios ni IA generativa. Solo sirve si ya usan Google Cloud y necesitan conectar APIs o bases de datos privadas en esa plataforma (sin confirmar si su caso particular tiene costo cero).

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
