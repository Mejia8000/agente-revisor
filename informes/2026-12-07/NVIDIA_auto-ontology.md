# NVIDIA/auto-ontology

_Se revisaron los cambios: 32 commits, 290 archivos._

EN UNA LÍNEA: Plataforma de NVIDIA que conecta agentes de inteligencia artificial a bases de datos empresariales mediante grafos y reglas semánticas, evitando que el modelo use consultas desactualizadas.

UTILIDAD: Baja

## Qué es
Es un sistema en Python (con interfaz web) diseñado para conectar modelos de lenguaje a bases de datos relacionales (como Postgres, SQLite, Snowflake o BigQuery). Su objetivo es convertir preguntas en lenguaje natural a consultas SQL precisas (Text-to-SQL), usando capas de significado (ontologías), memoria de conversaciones pasadas y control de permisos por zonas.

## Qué cambió
En las últimas actualizaciones se incorporaron las siguientes mejoras y correcciones:
* **Control de consultas SQL obsoletas:** Ahora se guardan los enlaces exactos de las consultas aprobadas. Si una columna cambia de nombre, de tipo de dato o desaparece de la base de datos, el sistema marca la consulta como incompatible y bloquea su ejecución automática para evitar respuestas erróneas.
* **Límite de tiempo en conversaciones:** Se agregaron filtros para restringir la búsqueda en conversaciones pasadas hasta una fecha determinada (`recorded_through` / `recorded_before`). Esto evita que el modelo use información o cancelaciones ocurridas después del corte temporal solicitado.
* **Embeddings incrementales:** Al refrescar el catálogo de datos, el sistema ya no borra ni regenera todos los vectores desde cero. Ahora compara el texto y solo envía al modelo de embeddings las tablas o columnas nuevas o modificadas. Se añadió una herramienta por línea de comandos (`rebuild_catalog_embeddings`) para forzar la actualización si se cambia de modelo.
* **Adaptación de límites en SQL:** Se creó un conversor (`with_row_limit`) que usa la librería `sqlglot` para aplicar límites de filas según el motor de base de datos (por ejemplo, `FETCH FIRST` en Oracle o `TOP` en SQL Server en lugar del clásico `LIMIT`).
* **Corrección al limpiar consultas en SQLite:** Al quitar el prefijo innecesario `public.` en SQLite, ya no se alteran textos literales que contengan esa palabra (por ejemplo, cadenas como `'Public. Library'`).
* **Protección de contraseñas:** Se reforzó la ocultación de credenciales y claves privadas en las cadenas de conexión antes de guardarlas en registros de texto (logs) o enviarlas a la interfaz web.
* **Ajustes en la interfaz de usuario:** Se rediseñó la pantalla de perfil (permite subir foto cuadrada reducida a formato web), se añadió gestión de dueños y miembros en las "Zonas", y se sumó una pantalla para carga de archivos JSON (cuyo guardado en servidor permanente está sin confirmar, ya que en el código revisado solo se maneja en el estado local de la pantalla).

## Cosas útiles
* **Adaptar límites SQL entre dialectos:** El archivo `auto_ontology/utils/sql_limits.py` contiene una función reutilizable para agregar límites (`LIMIT`, `TOP`, `FETCH FIRST`) a sentencias SQL genéricas sin romper la sintaxis de cada motor.
* **Limpieza de SQL sin romper texto:** En `auto_ontology/retrieval/text_to_sql/agents/sql_execution.py`, la función `_sanitize_sql_for_dialect` muestra cómo recortar partes del código SQL inspeccionando el árbol sintáctico sin regenerar el texto completo ni alterar valores entre comillas.
* **Lógica de sincronización de vectores:** En `auto_ontology/utils/catalog_embed_sync.py` se muestra cómo calcular diferencias entre lo almacenado en base de datos vectorial y el origen para ahorrar llamadas a APIs de pago o externas.

## Avisos
* **Requisitos técnicos:** Necesita una base de datos PostgreSQL con la extensión `pgvector` activada para funcionar, además de Python 3.10+ y dependencias complejas.
* **Consumo de modelos:** Aunque el código es abierto, el cálculo de embeddings y la generación de respuestas dependen de llamadas a APIs de modelos de lenguaje (por defecto orientados a endpoints de NVIDIA o compatibles con OpenAI).
* **Licencia:** Apache 2.0 (código abierto permisivo para uso personal o comercial).
* **Complejidad:** No es una librería ligera para scripts sueltos, sino una arquitectura pensada para servicios completos con interfaz gráfica en Next.js/React.

## ¿Sirve para sus proyectos?
**No** (como sistema completo).

* **Por qué no:** Está pensado para entornos corporativos con esquemas de bases de datos grandes y requiere montar PostgreSQL con `pgvector` y múltiples servicios. Para automatizaciones personales o apps web sencillas con APIs gratuitas, añade una sobrecarga técnica desproporcionada.
* **Qué sí se puede aprovechar:** Si estás construyendo un conector propio de Text-to-SQL o automatizaciones que consultan bases de datos, puedes copiar funciones específicas de sus archivos de utilidades (como el manejo de sintaxis SQL con `sqlglot` o la rutina para no re-indexar vectores innecesariamente).
