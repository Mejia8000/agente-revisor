# NVIDIA/auto-ontology

_Se revisaron los cambios: 19 commits, 300 archivos._

EN UNA LÍNEA: Auto Ontology es un framework de NVIDIA para crear capas semánticas basadas en grafos sobre datos, con muchas actualizaciones en banderas de características, consultas SQL y citas de respuestas.

UTILIDAD: baja

## Qué es
Hechos:
- Es un framework Python para construir capas de razonamiento semántico basadas en grafos sobre datos.
- Permite generación determinística de consultas, mejor recuperación de contexto y IA más explicable para flujos de trabajo con LLM y agentes.
- Tiene 18 985 estrellas en el repositorio.
- El código usa PostgreSQL, SQLAlchemy, psycopg y modelos de lenguaje (LLM).
- Los archivos nuevos llevan licencia Apache-2.0.
Suposiciones:
- Que el framework está listo para usar en producción tras estos cambios: sin confirmar.
- Que todas las funciones descritas en la documentación funcionan juntas sin errores: sin confirmar.

## Qué cambió
Hechos:
- Se añadió un registro de banderas de características (feature_flags.json) con 18 banderas y sus valores por defecto.
- Se añadió feature_flags.py para leer banderas desde Postgres, variables de entorno o el registro.
- Se eliminó ingestion_service/config.py; ahora las banderas se leen desde infra/feature_flags.py.
- Se cambiaron nombres de configuración: por ejemplo, PREVENT_SEMANTIC_FK_DB_QUERIES ya no se lee y fue reemplazado por SEMANTIC_FK_VALIDATION_ENABLED (con significado opuesto).
- Se añadieron migraciones de base de datos para columnas is_not_useful en catalog_column y created en catalog_schema.
- Se añadió el módulo retrieval/evidence para manejar referencias y citas de evidencia.
- Se añadió requirements.py para retener consultas que no muestran lo que la pregunta pide.
- Se modificó compile.py para que etapas de compilación dependan de banderas (familias de términos, atributos SQL, tablas puente, descripciones, etc.).
- Se modificó el frontend: ahora hay una página "Management" con todas las banderas, en lugar de páginas separadas para Agent Settings, PII Settings y Semantic Compilation.
- Se añadió un script para generar el registro de banderas del frontend desde el registro de Python.
Suposiciones:
- Que los cambios no rompen instalaciones existentes que usaban los nombres antiguos de configuración: sin confirmar.
- Que el frontend generado está sincronizado con el registro de Python: sin confirmar.

## Cosas útiles
Hechos:
- Código Python reutilizable para conectores a bases de datos, generación de SQL y gestión de ontologías.
- Ejemplos de pruebas (tests) que muestran cómo usar las funciones.
- Banderas de características para encender o apagar funciones sin cambiar código.
- API de configuración para cambiar banderas desde el frontend.
- Ejemplos de código para citas de evidencia y respuestas basadas en turnos de conversación.
Suposiciones:
- Que estos ejemplos se pueden copiar directamente a otros proyectos sin adaptarlos mucho: sin confirmar.

## Avisos
Hechos:
- Requiere PostgreSQL (se menciona psycopg, catálogos, esquemas, etc.).
- Requiere modelos de lenguaje y posiblemente endpoints de inferencia (por ejemplo, NVIDIA NIM).
- Algunas funciones dependen de servicios externos como KumoRFM para predicciones.
- Licencia Apache-2.0.
- Cambios importantes: nombres de configuración cambiaron y algunas variables de entorno antiguas ya no se leen.
Suposiciones:
- Que no hay costos ocultos más allá de la infraestructura (base de datos, modelos LLM, servicios externos): sin confirmar.
- Que el framework es fácil de instalar y mantener para una sola persona: sin confirmar.

## ¿Sirve para sus proyectos?
No. Es un framework empresarial pesado que necesita PostgreSQL y está diseñado para equipos con bases de datos y modelos LLM, no para proyectos personales ligeros con IA gratis o automatizaciones simples de apps web.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
