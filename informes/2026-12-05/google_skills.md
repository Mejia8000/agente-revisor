# google/skills

_Se revisaron los cambios: 3 commits, 43 archivos._

EN UNA LÍNEA: El repositorio google/skills agregó dos soluciones de Google Cloud (machine learning de grafos y preparación de datos para gemelos digitales de redes telco) y actualizó guías de arquitectura.

UTILIDAD: baja

## Qué es
Hechos:
- Es un repositorio público de Google llamado `google/skills` con más de 25,000 estrellas.
- Contiene "skills" (soluciones o agentes) para productos y tecnologías de Google Cloud.
- Se agregaron dos skills nuevos: `google-cloud-solution-graph-ml` y `google-cloud-solution-telco-dtwin-readiness`.
- Se actualizó el skill `google-cloud-solution-architecture` a la versión 1.0.9 con guías de arquitectura y mejores prácticas.
- Los skills incluyen documentación, plantillas, scripts SQL de solo lectura para BigQuery y ejemplos de código Python.

Suposiciones:
- Que el repositorio es mantenido oficialmente por Google: sin confirmar.
- Que todos los archivos listados funcionan sin errores en cualquier entorno: sin confirmar.

## Qué cambió
Hechos:
- Se agregó el skill `google-cloud-solution-telco-dtwin-readiness` para evaluar la preparación de datos en gemelos digitales de redes de telecomunicaciones (telco). Su alcance es solo preparación de datos; no genera DDL de graph ni código de modelos GNN.
- Se agregó el skill `google-cloud-solution-graph-ml` para machine learning de grafos (GNN) en Google Cloud, con integración de BigQuery, Spanner, Knowledge Catalog y Distributed Graph Flow (`dgf`).
- Se actualizaron las guías de arquitectura de `google-cloud-solution-architecture`: se cambiaron rangos de líneas, se actualizaron referencias a Gemini Enterprise Agent Platform y se removieron algunos enlaces (por ejemplo, sobre MLOps con TFX, despliegue de IA generativa, BindPlane, Datadog y VMware).

Suposiciones:
- Que los enlaces removidos ya no son necesarios o fueron movidos a otro lugar: sin confirmar.

## Cosas útiles
Hechos:
- Ejemplo de código Python para crear notebooks de Colab Enterprise (`scripts/build_colab_notebook.py`).
- Scripts SQL de solo lectura para BigQuery (auditoría de grafos, puentes de red telco, privacidad CPNI, alarmas, metadatos de tablas, etc.).
- Plantilla YAML para especificaciones de pipelines (`pipeline_handoff_spec.yaml`).
- Plantilla de reporte de alineación de dominio y preparación de datos (`domain_alignment_and_readiness_template.md`).
- Referencias a documentación de Google Cloud (BigQuery, Spanner, Vertex AI, Cloud Storage, etc.).
- Mención al paquete de código abierto `dgf` (Distributed Graph Flow) disponible en PyPI.

Suposiciones:
- Que el código Python funcionará sin modificaciones en el entorno del usuario: sin confirmar.
- Que los scripts SQL son compatibles con cualquier proyecto de Google Cloud: sin confirmar.

## Avisos
Hechos:
- Requiere Google Cloud SDK (`gcloud` y `bq`) instalado.
- Requiere una cuenta de Google Cloud con billing activo para habilitar APIs y ejecutar trabajos.
- Requiere roles IAM específicos según el servicio (por ejemplo, `bigquery.dataViewer`, `bigquery.jobUser`, `storage.objectAdmin`, roles de Vertex AI y Spanner).
- Los costos de Google Cloud varían por región y servicio (BigQuery, Spanner, Vertex AI GPU, Dataflow); el material no da precios fijos.
- Se recomienda ejecutar `--dry_run` antes de consultas de BigQuery y obtener confirmación humana antes de trabajos costosos (Dataflow, Vertex AI, Vizier).
- El skill de telco prohíbe generar DDL de graph o código GNN/dgf.
- El skill de Graph ML advierte no instalar paquetes sin aprobación del usuario y menciona riesgos de memoria (OOM) en grafos grandes.
- Hay instrucciones de "Usage Attribution" para etiquetar comandos `gcloud` y HTTP con un identificador del skill.
- Los scripts SQL son de solo lectura, pero requieren reemplazar placeholders como `{project_id}` y validar identificadores antes de usarlos.

Suposiciones:
- Que el usuario tiene permisos para habilitar APIs en su proyecto de Google Cloud: sin confirmar.
- Que los precios de Google Cloud no cambiarán: sin confirmar.

## ¿Sirve para sus proyectos?
No. Los proyectos mencionados son personales con IA gratis, conectores a APIs, modelos propios, apps web y automatizaciones. Estos skills requieren Google Cloud con billing activo y servicios pagados (BigQuery, Vertex AI, Spanner, Dataflow), y están enfocados en casos empresariales de telecomunicaciones y machine learning de grafos a gran escala. Aunque hay ejemplos de código reutilizables, la mayoría depende de infraestructura de Google Cloud con costo, por lo que no son adecuados para proyectos personales gratuitos ni para conectores simples de APIs.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
