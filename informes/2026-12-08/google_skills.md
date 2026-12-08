# google/skills

_Se revisaron los cambios: 1 commits, 3 archivos._

EN UNA LÍNEA: Se añadió una guía para que agentes de IA aprendan a diagnosticar y medir el rendimiento y patrones de consulta en Google Cloud Bigtable.

UTILIDAD: Baja

## Qué es
Es parte de un repositorio oficial de Google que reúne instrucciones especializadas ("habilidades" o *skills*) para que agentes de inteligencia artificial sepan interactuar, configurar y solucionar problemas con productos de Google Cloud.

## Qué cambió
En la habilidad sobre Bigtable (`bigtable-basics`, versión 1.1.0):
- Se añadió un documento (`access_patterns.md`) con instrucciones de diagnóstico.
- Se enseña al agente a identificar 10 tipos de consultas en Bigtable y revisar cuellos de botella de latencia usando métricas de Cloud Monitoring.
- Se agregaron lineamientos para saber cuándo conviene usar funciones avanzadas como la capa en memoria (*in-memory tier*) o *Data Boost*.

## Cosas útiles
- **Plantillas de consultas PromQL:** Fórmulas listas para calcular tasas de eficiencia de lectura, latencia P99 y peticiones por segundo (QPS).
- **Ejemplo en cURL:** Comando para consultar directamente la API REST de Cloud Monitoring v3 desde la terminal.
- **Tabla de diagnóstico:** Guía que conecta síntomas de lentitud con su causa probable y solución técnica recomendada.

## Avisos
- **Costos:** Google Cloud Bigtable es un servicio de pago orientado a grandes volúmenes de datos. Requiere una cuenta con facturación activa en Google Cloud; no está pensado para planes gratuitos.
- **Requisitos:** Requiere tener instalada la herramienta `gcloud CLI`, permisos IAM específicos (`roles/bigtable.viewer`, `roles/monitoring.viewer`) y habilitar las APIs `bigtableadmin.googleapis.com` y `monitoring.googleapis.com`.
- **Límites:** El sistema de patrones de acceso no clasifica consultas hechas mediante GoogleSQL (se agrupan como desconocidas).
- **Riesgos:** La guía enfatiza que el agente debe pedir confirmación obligatoria al usuario antes de modificar bases de datos reales para evitar daños o costos accidentales.

## ¿Sirve para sus proyectos?
**No.**
Bigtable es un motor de base de datos NoSQL de escala masiva y costo elevado, pensado para grandes empresas y millones de operaciones. No encaja con proyectos personales que buscan usar IA gratuita, modelos propios locales o automatizaciones ligeras sin costos de infraestructura.
