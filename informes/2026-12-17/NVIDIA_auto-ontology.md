# NVIDIA/auto-ontology

_Se revisaron los cambios: 6 commits, 97 archivos._

EN UNA LÍNEA:
Marco de trabajo de NVIDIA para razonar sobre datos con IA que ahora recuerda conversaciones privadas por usuario y permite usar modelos de vectores de distintos tamaños.

UTILIDAD:
Media

## Qué es
Es un sistema en Python creado por NVIDIA que conecta bases de datos con modelos de inteligencia artificial. Su función es entender la estructura y el significado de los datos para generar consultas SQL exactas, responder preguntas y crear gráficos de conocimiento a partir de la información existente.

## Qué cambió
* **Memoria a partir de los chats:** La aplicación ahora aprende de las conversaciones que los usuarios tienen en el chat. Si una conversación queda inactiva por 30 minutos, las preguntas y respuestas exitosas se procesan y se guardan como memoria para consultas futuras.
* **Privacidad estricta por usuario:** La memoria generada pertenece únicamente al usuario que tuvo la conversación. Un usuario no puede buscar ni ver las memorias o fragmentos generados por otros usuarios.
* **Tamaño de vectores configurable (`EMBED_DIMENSIONS`):** Antes estaba fijo en 2048 dimensiones (el tamaño de los modelos de NVIDIA). Ahora se puede configurar mediante variables de entorno para usar otros tamaños (de 1 a 4000 dimensiones), lo que permite usar modelos abiertos como `bge-m3` (1024 dimensiones).
* **Ruta de red interna para MCP (Model Context Protocol):** Se agregó la variable `AUTO_ONTOLOGY_API_INTERNAL_URL` para que herramientas de agentes puedan conectarse al sistema dentro de una red local o entre contenedores sin exponer direcciones internas al usuario exterior.
* **Corrección en Snowflake:** Las columnas de números enteros que contienen valores vacíos (`NULL`) ya no pierden precisión al cargarse en tablas de datos de Python (*pandas*).
* **Visualización en la interfaz:** Se añadió un minimapa visual ("Ver en Exploración") en las fichas de términos, tablas y columnas para ver cómo se conectan entre sí.

## Cosas útiles
* **Soporte para modelos de vectores abiertos y gratuitos:** Al poder cambiar `EMBED_DIMENSIONS`, se abre la puerta a usar modelos gratuitos y locales como `bge-m3` en lugar de depender únicamente de la API de NVIDIA.
* **Búsqueda vectorial exacta por usuario (`retrieval_within`):** En el archivo `auto_ontology/vdb/postgres.py` hay una función útil para reutilizar: realiza búsquedas por similitud vectorial desactivando temporalmente el índice HNSW para calcular distancias exactas únicamente sobre los registros del usuario actual, evitando que registros ajenos tapen los resultados.
* **Lógica para convertir chats en turnos de memoria:** El archivo `auto_ontology/conversations/sources/app.py` contiene lógica reutilizable para agrupar mensajes de usuarios y asistentes, asociándolos a la base de datos consultada y descartando errores o consultas fallidas.

## Avisos
* **Límite y riesgo con los vectores:** La base de datos vectorial (PostgreSQL con la extensión *pgvector*) no permite cambiar el tamaño de los vectores sobre la marcha. Si cambias de modelo de embeddings o cambias `EMBED_DIMENSIONS`, las consultas fallarán y tendrás que borrar las tablas y volver a procesar todos los datos desde cero.
* **Requisitos técnicos:** Requiere PostgreSQL con extensión *pgvector* y servicios en segundo plano para procesar la información.
* **Costos de APIs:** Viene preconfigurado para endpoints de NVIDIA (`integrate.api.nvidia.com`). El uso continuado de estas APIs comerciales puede generar costos (*sin confirmar* si las cuotas iniciales de prueba son suficientes para uso a largo plazo).
* **Licencia:** Apache 2.0 (código abierto que permite uso personal y comercial).

## ¿Sirve para sus proyectos?
**No** para instalarlo y usarlo completo, pero **Sí** para copiar partes de su código.

* **Por qué no como sistema completo:** Es una herramienta diseñada para entornos empresariales grandes (con integraciones para Snowflake, Databricks, microservicios e interfaces complejas). Desplegarla para proyectos personales o automatizaciones sencillas requiere demasiados recursos de servidor y configuración excesiva.
* **Por qué sí para partes puntuales:** Si en tus apps web necesitas que la IA recuerde conversaciones filtradas por usuario o quieres almacenar vectores en PostgreSQL evitando que usuarios compartan contexto indebido, los archivos de base de datos (`postgres.py`) y de extracción de turnos de chat (`app.py`) tienen patrones directamente adaptables a tus propios proyectos.
