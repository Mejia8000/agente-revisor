# NVIDIA/auto-ontology

_Se revisaron los cambios: 70 commits, 153 archivos._

EN UNA LÍNEA: NVIDIA/auto-ontology es un framework de Python para crear capas de razonamiento semántico con grafos sobre datos, enfocado en flujos de trabajo con modelos de lenguaje y agentes.

UTILIDAD: media

## Qué es
- Es un framework de Python con licencia Apache-2.0 (hecho).
- Construye capas semánticas basadas en grafos sobre datos (hecho).
- Permite generar consultas de forma determinística, recuperar mejor contexto y hacer la IA más explicable para flujos de trabajo de LLM y agentes (hecho).
- Tiene 18 845 estrellas en GitHub según el material (hecho).
- Parece orientado a entornos empresariales o de almacenamiento de datos (sin confirmar).

## Qué cambió
- Se agregó manejo de conflictos al importar modelos: si hay conflicto de identidad, devuelve HTTP 409 con código model_import_conflict y no escribe nada (hecho).
- Se agregaron módulos para leer fuentes de conversación, como archivos JSON de chat, mediante ChatSource y un registro de fuentes (hecho).
- Se agregó una opción para verificar grafos de conversación contra los turnos originales, controlada por el feature flag conversation_verify_enabled, desactivada por defecto (hecho).
- Se agregó detección de tablas de extensión para demotar claves primarias a claves foráneas semánticas (hecho).
- Se agregó síntesis de respuestas para text-to-SQL, desactivada por defecto mediante la variable TEXT_TO_SQL_REACT_ANSWER_SYNTHESIS (hecho).
- Se agregó una herramienta read_turn para leer un turno de conversación completo por su identificador y número (hecho).
- Se agregó bloqueo para evitar importaciones de modelo concurrentes, usando un advisory lock de PostgreSQL (hecho).
- Se actualizó la documentación del servidor MCP para instalar desde GitHub, no desde PyPI (hecho).
- Se actualizó la dependencia antlr4-python3-runtime de la versión 4.9.3 a la 4.13.2 (hecho).
- Se incluyeron ruedas de kumo-relational versión 1.0.0 en el repositorio (hecho).

## Cosas útiles
- Código bajo licencia Apache-2.0, reutilizable (hecho).
- Ejemplos de código para conectores de bases de datos SQL y fuentes de conversación (hecho).
- Ejemplos de importación y exportación de modelos mediante API REST (POST /api/model/import y POST /api/model/export) (hecho).
- Ejemplos de pruebas para importación de modelos, búsqueda semántica y agentes de text-to-SQL (hecho).
- Herramienta para leer turnos de conversación almacenados (hecho).
- Las APIs y modelos de lenguaje mencionados pueden tener costos o límites de uso (sin confirmar).

## Avisos
- Requiere Python (hecho).
- Varios componentes usan PostgreSQL y dialectos de SQL (hecho).
- La síntesis de respuestas está desactivada por defecto (hecho).
- La importación de modelos con reemplazo requiere permiso de edición del catálogo (hecho).
- El servidor MCP no está publicado en PyPI; se instala desde GitHub (hecho).
- Puede requerir infraestructura que no es gratuita, como base de datos y servicios de modelo de lenguaje (sin confirmar).
- Puede ser complejo para proyectos personales sencillos (sin confirmar).

## ¿Sirve para sus proyectos?
No. Está diseñado para entornos con almacenes de datos y modelos de lenguaje, y parece requerir infraestructura (como PostgreSQL y posiblemente servicios de LLM) que no encaja con proyectos personales gratuitos sencillos. Aunque el código es reutilizable bajo licencia Apache-2.0 y puede servir como referencia, no es un conector ligero listo para usar en apps web pequeñas ni automatizaciones gratuitas.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
