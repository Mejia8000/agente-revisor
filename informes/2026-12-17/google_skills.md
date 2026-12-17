# google/skills

_Se revisaron los cambios: 5 commits, 32 archivos._

EN UNA LÍNEA: El repositorio google/skills actualizó varias habilidades de Google Cloud y Firebase, incluyendo cambios en versiones, documentación y comandos de gcloud.

UTILIDAD: media

## Qué es
Hechos:
- Es un repositorio público de Google llamado "skills" con 26.203 estrellas.
- Contiene guías y herramientas ("habilidades") para productos y tecnologías de Google.
- Entre las habilidades actualizadas hay herramientas para BigQuery, Cloud Armor, Cloud Monitoring, Cloud Run, Firebase para iOS y Data Lineage.

## Qué cambió
Hechos (según los archivos mostrados):
- Se actualizaron los números de versión de varias habilidades. Por ejemplo: ios-app-growth-developer pasó de 1.0.0 a 1.0.1; bigquery-migration-data-exporter de 1.1.1 a 1.1.2; bigquery-migration-sql-translator de 1.0.3 a 1.0.4; bigquery-migration-validator de 1.0.0 a 1.0.1; cloud-armor-crs-rule-upgrader de 1.0.3 a 1.0.4; cloud-monitoring-alert-configuration de 1.0.6 a 1.0.7; cloud-run-alert-configuration de 1.0.5 a 1.0.6; datalineage-bigquery-asset-impact-analysis de 1.0.3 a 1.0.4.
- En la habilidad de Firebase para iOS (ios-app-growth-developer): se documentó el SDK de Firebase Apple 13.x; se dice que Firebase 13.x solo se distribuye mediante Swift Package Manager y binarios (ya no por CocoaPods); se requiere Xcode 26.2+ y Swift 6.2.1/6.2.3 para Firebase 13.x; Firebase 12.x es la última versión disponible en CocoaPods.
- En las habilidades de BigQuery Migration: se quitó el acrónimo "(BQMS)" de varios nombres y descripciones; se actualizaron enlaces de documentación a docs.cloud.google.com; se actualizaron tablas de conversión de tipos de datos para Databricks y PostgreSQL; en la habilidad de traductor SQL se simplificó la referencia de configuración YAML.
- En Cloud Armor: se actualizaron comandos de gcloud (por ejemplo, deny(403) cambió a deny-403; matchedRulePriority cambió a priority; action cambió a configuredAction).
- En Cloud Monitoring y Cloud Run: se ajustaron reglas de alertas PromQL (para ventanas mayores a 25 horas se omite el campo duration y se usa evaluation_interval = "300s"); se eliminó alert_strategy { auto_close = "604800s" } de varios ejemplos de Terraform; se corrigió un nombre de variable de startup latency (de SECONDS a MS).
- En Data Lineage: se cambiaron las URLs de documentación de dataplex a knowledge-catalog.

Suposiciones (sin confirmar):
- Que los cambios de URL de Data Lineage significan que el producto se mudó oficialmente de Dataplex a Knowledge Catalog.
- Que Firebase 13.x es obligatorio para nuevos proyectos de iOS (el material solo dice que es la última versión y que CocoaPods se queda en 12.x).

## Cosas útiles
- Ejemplos de código Terraform para alertas de Cloud Monitoring y Cloud Run (archivos .tf con google_monitoring_alert_policy).
- Scripts de gcloud para Cloud Armor (auditoría, actualización de reglas, modo previo, monitoreo en Cloud Logging).
- Scripts Python para exportar datos de BigQuery Migration (PostgreSQL, Databricks) a Parquet.
- Guías de configuración YAML para traducción de SQL de BigQuery Migration.
- Ejemplos de comandos gcloud para validación de migraciones de BigQuery.
- Documentación para actualizar el SDK de Firebase en iOS (Swift y Objective-C).

## Avisos
Hechos:
- Muchas herramientas requieren Google Cloud CLI (gcloud) y una cuenta de Google Cloud con facturación activa.
- Algunas habilidades requieren permisos de IAM específicos en Google Cloud (por ejemplo, roles de BigQuery, Cloud Storage, Secret Manager).
- Firebase 13.x para iOS requiere Xcode 26.2+ y macOS 11.0+ (para watchOS 8.0+); no funciona con CocoaPods.
- BigQuery Migration puede generar costos en Google Cloud (BigQuery, Cloud Storage).
- Cloud Armor tiene un límite de 200 reglas (guardrail mencionado en la descripción).
- Algunas alertas de Cloud Monitoring rechazan configuraciones si la ventana de tiempo supera las 25 horas.
- No se muestra información de licencia en el material proporcionado.

Suposiciones (sin confirmar):
- Que todos los ejemplos de código son gratuitos de usar (no se muestra licencia).

## ¿Sirve para sus proyectos?
No. La mayoría de estas habilidades están orientadas a Google Cloud empresarial (BigQuery, Cloud Armor, Cloud Monitoring, Cloud Run, Data Lineage) y requieren cuenta de Google Cloud, facturación y permisos de IAM, por lo que no son directamente útiles para proyectos personales gratuitos sin Google Cloud. Solo podría servir si usa Google Cloud en sus proyectos personales o necesita actualizar una app iOS con Firebase.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
