# NVIDIA/auto-ontology

_Se revisaron los cambios: 1 commits, 13 archivos._

EN UNA LÍNEA: NVIDIA/auto-ontology es un framework Python que agrega capas de razonamiento semántico sobre bases de datos para mejorar consultas y explicabilidad con IA.
UTILIDAD: media

## Qué es
Hechos:
- Repositorio público en GitHub llamado NVIDIA/auto-ontology con 18 367 estrellas.
- Es un framework escrito en Python para crear capas de razonamiento semántico basadas en grafos sobre datos.
- Permite generar consultas determinísticas, recuperar mejor contexto y hacer la IA más explicable en flujos de trabajo con LLM y agentes.
- Incluye código de backend (Python) y un archivo de frontend (TypeScript en frontend/lib/column-types.ts).

Suposiciones (sin confirmar):
- Que lo mantiene NVIDIA (el nombre del repositorio lo sugiere, pero el material no lo dice explícitamente).
- Que es gratuito de usar (no se muestra la licencia en el material).

## Qué cambió
Hechos (según el commit y el código mostrado):
- Commit: "Feat/semantic fk value confirmation (#764)".
- Se agregó la función `_join_columns` para obtener nombres, tipos de datos y detectar valores con espacios alrededor ("padded").
- Los resultados de `find_join_path` y `find_table_bridge` ahora incluyen `source_type`, `target_type` y `trim`.
- Se agregó el campo `table_description` a los contextos de columnas y tablas.
- En `catalog.py` se agregaron `_dialect` y `_join_operand` para generar SQL de joins con `TRIM` y `CAST` según el tipo de dato y el dialecto (por ejemplo, Postgres o MySQL).
- Se agregó `is_padded` en `semantic/fk_values.py` para detectar espacios al inicio o final de valores de texto.
- Se agregó `FkMeaningJudgement` en `semantic/models.py`: un modelo para que un LLM juzgue si una clave foránea inferida se refiere a su tabla destino, usando solo nombres y descripciones, sin mostrar valores.
- En `semantic/semantic_fk.py` se agregó una "coincidence guard": si una clave destino contiene casi todos los valores del rango de la clave foránea y los nombres no comparten palabra, se pide al LLM un juicio de significado antes de guardar la relación.
- Se agregó `is_string_type` en `utils/column_types.py` para identificar tipos de dato que son texto puro (excluye JSON, XML, arrays y otros).
- Se actualizó el frontend con la misma lógica de tipos de dato editables.
- Se agregaron y actualizaron muchas pruebas unitarias.

Suposiciones (sin confirmar):
- Que todos los archivos modificados pertenecen al único commit mencionado.
- Que los comentarios del código sobre comportamiento de bases de datos (ClickHouse, SQL Server, timeouts) son exactos en uso real.

## Cosas útiles
Hechos:
- Ejemplos de código Python reutilizables: `_join_operand`, `_full_counts`, `_passes_coincidence_guard`, `_judge_by_meaning`, `is_padded`, `is_string_type`.
- Pruebas unitarias en `test_semantic_fk.py`, `test_fk_values.py`, `test_react_catalog.py` y `test_column_types.py` que muestran cómo usar las funciones.
- Ejemplo de generación de SQL para joins con `TRIM` y `CAST` según el dialecto de la base de datos.
- Ejemplo de uso de un LLM para juzgar relaciones semánticas sin exponer datos (`FkMeaningJudgement`).
- Dependencias mencionadas: Python, SQL, sqlglot, langchain_core, pandas (en pruebas).

Suposiciones (sin confirmar):
- Que todo el código se puede usar sin costo (no se muestra la licencia).
- Que los ejemplos de prueba funcionan en otros proyectos sin adaptaciones.

## Avisos
Hechos:
- Requiere una base de datos relacional (SQL) y conectores a esa base de datos.
- Requiere un modelo de lenguaje (LLM) para varias funciones clave.
- Algunas funciones consultan la base de datos, lo que puede generar costo o lentitud según el warehouse.
- Hay límites definidos en el código: por ejemplo, `_CAPPED_FK_VALUES = 1000`, `_MIN_MATCHED_VALUES = 3`, `_DENSE_KEY_SHARE = 0.9`.
- Los tipos de dato que no son texto puro (arrays, structs, map, JSON en ciertos contextos) no se tratan como texto para operaciones como `TRIM`.
- Si se activa `PREVENT_SEMANTIC_FK_DB_QUERIES`, se desactivan las consultas al warehouse y la validación de joins.
- El juicio de significado del LLM puede fallar o no devolver respuesta; en ese caso la relación no se guarda.

Suposiciones (sin confirmar):
- Que no hay costo directo por usar el repositorio (depende de la licencia y de servicios externos como LLM y base de datos).
- Que es seguro para usar en producción (no se audita la seguridad en este material).

## ¿Sirve para sus proyectos?
Sí, si el proyecto usa una base de datos SQL y necesita inferir joins automáticamente con IA; permite conectores a bases de datos y usar modelos propios, lo que encaja en proyectos personales con IA y automatizaciones de datos. No sirve si el proyecto solo se conecta a APIs sin una base de datos relacional.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
