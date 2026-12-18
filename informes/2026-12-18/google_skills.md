# google/skills

_Se revisaron los cambios: 4 commits, 22 archivos._

EN UNA LÍNEA: El repositorio de Google "skills" agregó una herramienta para revisar cumplimiento de Google Cloud, un agente para mover datos y actualizó sus complementos para desarrolladores.
UTILIDAD: media

## Qué es
Hechos:
- Es un repositorio público llamado google/skills con 26 231 estrellas.
- Su descripción dice que contiene "habilidades" (skills) para productos y tecnologías de Google.
- Incluye una nueva skill llamada Assured Workloads Violation Assessor, que solo lee (no cambia nada) y revisa violaciones de cumplimiento en Google Cloud.
- Incluye un nuevo complemento llamado Data Analytics Migration Agent (versión 0.1.0) para mover almacenes de datos a Google Data Cloud (BigQuery, Spark, Airflow y Lakehouse Catalog).
- Incluye actualizaciones al complemento google-cloud-developer (versión 1.1.26) con avisos de privacidad y términos de servicio de Google Cloud.
- Incluye una corrección en la skill de observabilidad de redes de Google Cloud (Cloud Armor).

Suposiciones:
- sin confirmar: que este es un repositorio oficial de Google (las direcciones web y la descripción lo sugieren, pero el material no lo dice explícitamente).

## Qué cambió
Hechos:
- Se agregó la skill Assured Workloads Violation Assessor con scripts de Python, plantillas de reporte y reglas de filtrado.
- Se agregó el submódulo data-analytics-migration-agent en la carpeta de complementos de datos.
- Se actualizaron varios archivos del complemento google-cloud-developer: versión de 1.1.25 a 1.1.26, enlaces de privacidad y términos, y una sección "Privacy" en los archivos README.
- Se corrigió la sintaxis de Cloud Armor en la skill de redes: ahora usa comparaciones explícitas (por ejemplo, método igual a POST) en lugar de un operador de lista no soportado.

Suposiciones:
- sin confirmar: que los cambios funcionan igual en todas las versiones de Google Cloud.

## Cosas útiles
Hechos:
- Dos scripts de Python incluidos: fetch_violations.py y summarize_violations.py. Usan solo librerías estándar de Python (no se necesitan paquetes externos).
- Ejemplos de comandos gcloud y llamadas a la API pública de Assured Workloads.
- Plantillas de reporte para mostrar scorecards de cumplimiento y detalles de una violación específica.
- Complementos y conectores para servicios de Google Cloud como Cloud SQL, Firestore, Dataproc, BigQuery, Cloud Run, GKE y Gemini.

Suposiciones:
- sin confirmar: que los scripts se pueden copiar y usar sin cambios en cualquier computadora.

## Avisos
Hechos:
- La skill de cumplimiento requiere instalar Google Cloud CLI (gcloud), curl y Python 3.9 o superior.
- Requiere iniciar sesión con gcloud (gcloud auth login) o usar una cuenta de servicio.
- Requiere un proyecto de Google Cloud con cuenta de facturación activa y la API assuredworkloads.googleapis.com habilitada.
- Requiere permisos: rol assuredworkloads.viewer en la organización y rol serviceusage.serviceUsageConsumer en el proyecto de facturación.
- Es de solo lectura: no corrige ni acepta violaciones.
- Hay dos formas de ver las violaciones (Assured Workloads y Data Boundary) con regiones distintas (45 y 39 regiones).
- El complemento google-cloud-developer usa una clave de API (DEVELOPERKNOWLEDGE_API_KEY) para su servidor de conocimiento.
- Leer violaciones no se factura según el material, pero se necesita un proyecto con facturación activa. Otros servicios de Google Cloud pueden tener costo.

Suposiciones:
- sin confirmar: que no hay costo por usar los scripts o complementos en sí (solo posible costo de los servicios de Google Cloud subyacentes).

## ¿Sirve para sus proyectos?
No. Requiere cuenta de Google Cloud, proyecto con facturación, CLI gcloud y permisos de administrador, por lo que no es una herramienta de inteligencia artificial gratis sin cuenta de nube. Puede ser útil solo si ya usan Google Cloud y necesitan revisar cumplimiento, migrar datos o automatizar tareas en esa nube.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
