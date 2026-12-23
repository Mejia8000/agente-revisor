# NVIDIA/auto-ontology

_Se revisaron los cambios: 32 commits, 77 archivos._

EN UNA LÍNEA: NVIDIA/auto-ontology es un framework Python que crea capas de razonamiento semántico sobre bases de datos para mejorar consultas con IA y agentes.
UTILIDAD: media

## Qué es
- Repositorio de NVIDIA con 20 861 estrellas.
- Framework Python para construir capas semánticas basadas en grafos sobre datos.
- Genera consultas determinísticas, recupera contexto y hace más explicable la IA en flujos de trabajo de LLM y agentes.
- Se conecta a varias bases de datos: Postgres, BigQuery, ClickHouse, Databricks, Fabric, MySQL, ODBC, Oracle, SQLite, Snowflake y Redshift.
- Los archivos nuevos llevan encabezado con licencia Apache-2.0.

## Qué cambió
Hechos (lo que muestra el material):
- Se guarda el nombre de la restricción (constraint_name) de las claves foráneas para saber qué columnas se unen como una sola clave compuesta.
- Postgres permite filtrar por lista de esquemas (schemas) en la URL de conexión y en la interfaz de usuario.
- Se ignoran vistas de extensiones (por ejemplo pg_stat_statements) al catalogar tablas en Postgres.
- Se reconocen como fallos de infraestructura los errores PoolTimeout y las conexiones cerradas por el servidor, para poder reintentarlos.
- El intervalo de ingestión se lee de la variable INGEST_INTERVAL_HOURs (solo horas enteras del 1 al 8784; predeterminado 24).
- Se pueden tomar muestras aleatorias de filas en Snowflake, DuckDB, Databricks, Spark, Postgres y Trino, en lugar de solo las primeras filas.
- Las columnas con pocos valores distintos (categorías) pueden obtener su lista completa de valores, y se marca si la lista está completa o son solo ejemplos.
- Si el modelo de lenguaje se olvida de describir alguna columna, se le vuelve a pedir solo esas columnas.
- Las partes de una clave primaria compuesta pueden sugerirse como claves foráneas.
- La gestión de archivos subidos tiene paginación, ordenamiento y filtrado por tipo y estado en la interfaz web.
- Hay nuevos estados de subida, como "ingest stalled" (ingestión detenida) y "delete failed" (borrado fallido).
- Se agregaron pruebas para conectores, perfilado de datos, descripciones de columnas y la interfaz de archivos.

Suposiciones:
- sin confirmar: que todos los conectores funcionen igual de bien en producción.
- sin confirmar: que el muestreo aleatorio reduzca costos de uso de modelos de lenguaje.

## Cosas útiles
- Código de conectores para múltiples bases de datos, reutilizable en otros proyectos Python.
- Ejemplos de pruebas para conectores, lógica de perfilado y descripciones generadas por IA.
- Lógica de paginación y filtrado de archivos subidos (backend y frontend TypeScript/React).
- Migraciones de base de datos (alembic) para agregar columnas y tablas nuevas.
- Ejemplos de manejo de errores de conexión y reintentos.
- Nota: el material no incluye modelos de IA entrenados ni APIs gratuitas específicas; el código se conecta a modelos de lenguaje externos cuyo costo no se detalla.

## Avisos
- Requiere una base de datos compatible y variables de entorno como CONNECTION_STRINGS.
- Algunas funciones dependen de servicios externos de LLM; el material no confirma si son gratuitos.
- Las pruebas en vivo requieren una base de datos Postgres accesible (variable POSTGRES_USER).
- Licencia Apache-2.0 en los archivos revisados, pero hay que revisar las dependencias por separado.
- El intervalo de ingestión solo acepta horas enteras; cualquier otro valor usa el predeterminado de 24 horas sin mostrar error.
- Hay cambios en la estructura de la base de datos (migraciones) que deben aplicarse antes de usar la nueva versión.

## ¿Sirve para sus proyectos?
Sí, para apps web y automatizaciones que necesiten conectar varias bases de datos y generar consultas con IA. Para proyectos personales con IA gratis solo sirve si ya se tiene un modelo de lenguaje gratuito o propio, porque el repositorio no incluye modelo gratuito ni confirma que las APIs externas de lenguaje sean gratis.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
