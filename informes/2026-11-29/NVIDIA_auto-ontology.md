# NVIDIA/auto-ontology

_Se revisaron los cambios: 24 commits, 38 archivos._

EN UNA LÍNEA:
Actualización de auto-ontology con validación de columnas en SQL, soporte para términos de respaldo (fallback) y mejoras al conector de SQLite.

UTILIDAD:
Baja

## Qué es
Es una librería y servicio en Python creado por NVIDIA para generar capas semánticas basadas en grafos sobre bases de datos. Sirve para ayudar a sistemas de inteligencia artificial (LLMs y agentes) a traducir preguntas en lenguaje natural a consultas SQL precisas y estructuradas.

## Qué cambió
- **Validación estática de SQL:** Añadida la función `find_unresolved_columns` (usando `sqlglot`) que revisa si una consulta hace referencia a columnas inexistentes según el catálogo, devolviendo un error HTTP 422 sin necesidad de ejecutar el SQL. Soporta particularidades de dialectos (como aliases y pseudocolumnas en SQLite, PostgreSQL, DuckDB, etc.).
- **Términos de respaldo (Fallback Terms):** Se añadió a la base de datos (con migraciones Alembic) una columna `generation_status` y `generation_note`. Permite marcar cuándo un término fue generado por la IA o cuándo se usó un texto comodín temporal por fallo del modelo.
- **Detección de tipos en SQLite:** Cuando una columna se define en SQLite sin un tipo de dato, el conector ahora analiza las primeras 1000 filas para inferir si los datos almacenados son `INTEGER`, `REAL`, `BLOB` o `TEXT`, evitando errores en comparaciones.
- **Visualización y datos numéricos:** Mejoras en la limpieza de datos antes de generar gráficos; evita que valores como códigos postales (`02134`) se conviertan erróneamente en números (`2134`).
- **Mapeo de embeddings:** Correcciones para que los ejemplos de columnas (`sample_values`) se procesen correctamente y se distingan tablas con nombres sensibles a mayúsculas/minúsculas.

## Cosas útiles
- La función de validación estática de consultas SQL (`find_unresolved_columns`) dentro de `auto_ontology/catalog/parsers/unresolved_columns.py` puede ser extraída o reutilizada si necesitas verificar código SQL contra esquemas definidos sin correr la consulta.
- Código reutilizable para inferir tipos de datos no declarados en SQLite muestreando filas con `typeof()` en `auto_ontology/connectors/sqlite.py`.

## Avisos
- **Licencia:** Apache-2.0 (permite uso comercial, modificación y distribución sin costo).
- **Costos/Modelos:** El proyecto en sí es software de código abierto, pero su proceso de extracción semántica requiere acceso a modelos de lenguaje (LLM), lo que puede incurrir en costos de tokens según el proveedor que configures.
- **Requisitos de infraestructura:** Utiliza PostgreSQL para su capa interna de datos (DAL), migraciones con Alembic, empaquetado para despliegue en Kubernetes mediante Helm, y FastAPI para la capa web.
- **Riesgos:** La actualización incluye migraciones de esquema en la base de datos (revisión `8d94b61ac2f0`), requiriendo actualizar el esquema con Alembic si ya se utilizaba una versión previa.

## ¿Sirve para sus proyectos?
No.
- **Por qué:** Está diseñado para infraestructuras pesadas de datos empresariales, almacenes de esquemas relacionales complejos y despliegues con Kubernetes/Helm. Para proyectos personales con APIs gratuitas, conectores ligeros, automatizaciones o apps web sencillas, introduce una sobrecarga técnica excesiva cuando una integración directa (por ejemplo, con LangChain, LlamaIndex o llamadas directas a APIs de LLM) es mucho más simple y suficiente.
