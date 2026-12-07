# google/skills

_Se revisaron los cambios: 13 commits, 40 archivos._

EN UNA LÍNEA: El repositorio google/skills agregó skills nuevas para Google Cloud ML Diagnostics, soporte de Amazon Redshift en migración de datos, mejoras en Cloud Run y actualizaciones de Genkit y logging de seguridad.

UTILIDAD: media

## Qué es
Es un repositorio de Google con módulos, scripts y referencias llamados "skills" para usar productos de Google Cloud, especialmente con agentes de IA. Tiene 25 755 estrellas.

## Qué cambió
Hechos:
- Se agregaron dos skills nuevas de Google Cloud ML Diagnostics (versión 0.1.0): una para descubrir e inspeccionar ejecuciones de ML y otra para configurar infraestructura, ambas usando la API Cluster Director.
- Se agregó un plugin de SRE para Google Cloud en los marketplaces de agentes.
- El skill de migración de datos a BigQuery ahora soporta Amazon Redshift (versión 1.1.0).
- El skill de extracción de metadatos mejoró el soporte de Amazon Redshift (versión 1.1.0).
- El skill de Cloud Run amplió su referencia de comandos con instancias, worker pools, Cloud Run Compose, proxy, tráfico y rollbacks (versión 1.0.5).
- Los skills de Genkit para Dart, Go, JavaScript y Python se actualizaron a versión 1.0.1.
- El skill de logging de seguridad se actualizó a versión 1.1.0 con nuevas referencias de Google Workspace y Microsoft 365.
- Se importaron skills de Genkit desde otro repositorio de GitHub.
- Se corrigieron enlaces rotos en el flujo de revisión de links.

Suposiciones (sin confirmar):
- Que los skills nuevos están listos para usar en proyectos reales.
- Que el plugin de SRE es estable.

## Cosas útiles
- Plantilla de Python para exportar datos de Amazon Redshift a SQL y Parquet sin dependencias de base de datos.
- Script de auditoría de requisitos de solo lectura para ML Diagnostics.
- Ejemplos de comandos gcloud run para desplegar servicios, jobs, worker pools, instancias y Cloud Run Compose.
- Ejemplos y referencias para Genkit en Dart, Go, JavaScript y Python.
- Referencias de mejores prácticas de logging de seguridad para Google SecOps, Windows, Linux, Kubernetes y SaaS.

## Avisos
Hechos del material:
- El skill de ML Diagnostics pide confirmar una cuenta de facturación activa en Google Cloud.
- Varios comandos usan gcloud y necesitan la componente alpha.
- Algunas funciones de ML Diagnostics están en Preview.
- El skill de logging de seguridad tiene licencia Apache-2.0.

Suposiciones (sin confirmar):
- Que usar Google Cloud puede tener costos (el material no muestra precios exactos).
- Que las normas de seguridad de EE. UU. mencionadas aplican al usuario.

## ¿Sirve para sus proyectos?
Sí, con condiciones. Sirve para apps web y automatizaciones si se usan Cloud Run o Genkit, y para proyectos personales con IA si se tiene cuenta de Google Cloud. Puede no servir si se busca algo totalmente gratis sin cuenta de nube, porque varios skills requieren gcloud y facturación (sin confirmar si hay un nivel gratuito suficiente).

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
