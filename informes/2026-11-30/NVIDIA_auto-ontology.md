# NVIDIA/auto-ontology

_Se revisaron los cambios: 15 commits, 38 archivos._

EN UNA LÍNEA: NVIDIA Auto Ontology es una biblioteca gratuita y abierta de Python que crea automáticamente mapas semánticos sobre bases de datos para ayudar a agentes de IA a responder con más precisión y explicar sus respuestas.

UTILIDAD: media

## Qué es
- Es un framework de Python de código abierto con licencia Apache-2.0.
- Construye automáticamente una "ontología": un mapa que relaciona conceptos de negocio (por ejemplo, "cliente activo") con las tablas y columnas reales de las bases de datos.
- Expone ese mapa a agentes de IA mediante MCP, CLI y API.
- Soporta 11 motores de bases de datos, entre ellos PostgreSQL, MySQL, SQL Server, BigQuery, Snowflake, SQLite y DuckDB.
- Funciona con modelos de lenguaje de NVIDIA NIM o cualquier endpoint compatible con OpenAI.
- Incluye opciones para conectar bases de datos, validar consultas SQL y hacer predicciones con el servicio externo KumoRFM.
- Tiene 18,196 estrellas en GitHub.

## Qué cambió
- Se agregó BigQuery como conector con formulario en la interfaz web, autenticación mediante clave de servicio o credenciales predeterminadas de la aplicación, y soporte para proyectos y datasets.
- Las contraseñas en las URLs de los conectores ahora se ocultan en los registros del sistema.
- Se agregó un gateway local (catalog_gateway) para conectar con la API de predicciones de Kumo a través de NVIDIA API Catalog.
- Se activó la versión compilada de sqlglot (sqlglot[c]) para procesar SQL más rápido (sin confirmar que sea realmente más rápido en la práctica).
- El ciclo de razonamiento ReAct ahora puede ofrecer una herramienta opcional para preguntar al usuario ("ask_user"), desactivada por defecto y solo disponible en episodios de SQL.
- Las predicciones con KumoRFM ahora aceptan una fecha de origen y una fecha de corte de contexto para evitar usar información futura.
- El sistema de cobertura ahora considera como "cubierto" un concepto si aparece exactamente como valor almacenado en una columna recuperada, excluyendo columnas con datos sensibles (PII).
- Se agregaron pruebas automatizadas para BigQuery, el gateway, las fechas de predicción, la cobertura de valores y la herramienta de preguntas al usuario.
- La interfaz web ahora muestra campos específicos de BigQuery: nombre de conexión, proyecto de facturación, modo de autenticación, clave JSON, datasets y ubicación.

## Cosas útiles
- Código bajo licencia Apache-2.0, libre de usar y modificar sin costo.
- Conectores listos para 11 bases de datos.
- Ejemplos de código en Python para conectar bases de datos, generar ontologías y ejecutar consultas con agentes.
- CLI y API para integrar con otros programas y flujos de trabajo.
- Soporte para MCP (Model Context Protocol) para conectar con clientes de IA.
- Archivos de Docker y Docker Compose para instalar la base de datos y la aplicación juntos.
- Pruebas de ejemplo que se pueden reutilizar para validar conectores y agentes.

## Avisos
- Requiere Docker con Compose v2 y Python 3.12 o 3.13.
- Requiere claves de API de NVIDIA (formato nvapi-...) para los modelos de lenguaje; no se confirma si existen planes gratuitos permanentes (sin confirmar).
- KumoRFM es un servicio externo opcional; usarlo implica enviar datos fuera del entorno local y puede tener costos o límites que no se detallan en el material (sin confirmar precios).
- La herramienta para preguntar al usuario está desactivada por defecto; solo funciona si quien lo instala la activa y provee una función para hacer la pregunta.
- Algunas funciones de predicción dependen de una clave NVIDIA_API_KEY válida.
- El conector de MySQL usa una licencia GPL-2.0 con excepción de Oracle, lo que puede limitar cómo se combina con otro software.
- El proyecto está orientado a entornos empresariales con bases de datos grandes; puede ser complejo para proyectos personales pequeños.

## ¿Sirve para sus proyectos?
No. Sus proyectos son personales, con IA gratis, conectores simples a APIs y automatizaciones web. Esta herramienta requiere Docker, claves de API de NVIDIA y posiblemente servicios externos como KumoRFM, cuyos costos no se confirman en el material (sin confirmar). Además, está diseñada para bases de datos empresariales y agentes complejos, por lo que es más pesado de lo necesario para conectores simples o automatizaciones personales. Solo sería útil si se construye una app web que necesite conectar varias bases de datos y un agente de IA que explique sus consultas SQL, y se disponga de las claves de API requeridas.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
