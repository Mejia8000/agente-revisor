# NVIDIA/auto-ontology

_Se revisaron los cambios: 129 commits, 161 archivos._

EN UNA LÍNEA: Marco de trabajo en Python y Next.js para crear capas semánticas de datos para agentes de IA, que ahora optimiza la carga vectorial con PostgreSQL y añade filtros avanzados y etiquetas a esquemas.

UTILIDAD: Baja

## Qué es
Es un sistema desarrollado por NVIDIA que organiza los datos de bases de datos en un "grafo semántico" (una red de conceptos y relaciones). Su objetivo es que los modelos de lenguaje (LLM) y agentes de IA entiendan la estructura de los datos para generar consultas SQL correctas y explicables, sin inventar datos.

## Qué cambió
En esta actualización (129 cambios en el código):
- **Etiquetas en esquemas:** Ahora se pueden asignar etiquetas a esquemas completos de bases de datos, no solo a tablas o columnas.
- **Auditoría de análisis:** Se añadieron columnas automáticas para registrar la fecha de creación, modificación y el usuario responsable en análisis SQL y PQL.
- **Búsqueda y filtros avanzados:** El buscador global ahora permite navegar únicamente mediante filtros (sin escribir texto) y filtrar por dueño, fecha de modificación, zona, tipo de datos, certificación y cantidad de consultas vinculadas.
- **Inserción vectorial ultra rápida con `COPY`:** La base de datos vectorial (PostgreSQL con extensión `pgvector`) ahora usa el comando nativo `COPY` y tablas temporales para guardar y actualizar vectores en lote, evitando bloqueos y errores por caracteres nulos (`NUL`).
- **Prevención de colisiones al guardar:** Se agregaron bloqueos de fila (`FOR UPDATE`) en la base de datos para evitar que dos usuarios modifiquen o borren el mismo análisis SQL al mismo tiempo.
- **Correcciones en el catálogo:** Se descartan automáticamente muestras de datos binarias (como geometrías) que rompían la indexación de vectores.
- **Mejoras visuales en la interfaz:** Nuevo resaltado de sintaxis SQL, vista de tarjetas en la sección de analítica, vista previa rápida y ajustes en el grafo de exploración.

## Cosas útiles
- **Ejemplo reutilizable de carga masiva en PostgreSQL (`PostgresVDB._upsert_copy`):** Código en Python (`auto_ontology/vdb/postgres.py`) que muestra cómo hacer inserciones y actualizaciones masivas (*upserts*) ultrarrápidas de vectores y metadatos usando `COPY` de `psycopg`.
- **Componente de coloreado SQL (`HighlightedSql`):** Código en React/TypeScript (`frontend/common/HighlightedSql.tsx`) para resaltar sintaxis SQL en una aplicación web sin depender de librerías externas pesadas.
- **Modelos o APIs gratis:** Este repositorio no regala modelos ni créditos de API; actúa como software que debes alojar tú mismo.

## Avisos
- **Requisitos de infraestructura:** Requiere una base de datos PostgreSQL con la extensión `pgvector` instalada, además de dependencias pesadas en Python (SQLAlchemy, LangChain) y Node.js/Next.js para la interfaz.
- **Licencia:** Apache-2.0 (código abierto, permite uso comercial y modificaciones).
- **Costos:** El software es gratuito, pero para generar los vectores semánticos y hacer consultas requiere conectarse a modelos de lenguaje o de incrustación (embeddings) que pueden implicar costos de API (como endpoints de NVIDIA o OpenAI).
- **Complejidad:** No es una librería ligera para scripts simples; está pensada para entornos corporativos con catálogos de datos grandes.

## ¿Sirve para sus proyectos?
**No.** 
Para proyectos personales, automatizaciones sencillas o aplicaciones web pequeñas con APIs gratuitas, esta herramienta es excesivamente compleja e introduce demasiada sobrecarga de infraestructura (PostgreSQL dedicado, pgvector, esquemas de migración con Alembic y frontend complejo). Solo tendría sentido si tu proyecto específico fuera construir un catálogo empresarial con ontologías de datos para que un agente de IA consulte bases de datos corporativas enormes.
