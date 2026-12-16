# NVIDIA/auto-ontology

_Se revisaron los cambios: 22 commits, 33 archivos._

EN UNA LÍNEA:
Auto-Ontology suma importación de chats de Slack con filtro automático de contraseñas, modo de solo incrustaciones (embeddings) para MCP y correcciones en conectores de bases de datos.

UTILIDAD:
Baja

## Qué es
Es una plataforma en Python creada por NVIDIA para construir capas de razonamiento semántico y grafos sobre bases de datos relacionales. Su objetivo es ayudar a modelos de lenguaje (LLM) y agentes a generar consultas SQL deterministas y recuperar contexto de datos empresariales.

## Qué cambió
- **Importador de canales de Slack**: Nuevo conector (`SlackSource`) para procesar archivos JSON exportados de Slack. Organiza hilos de conversación, divide mensajes por días y detecta autores de flujos de trabajo automáticos.
- **Censura de credenciales y enlaces**: Se agregó limpieza automática (`redact`) en el texto de Slack para reemplazar por `[REDACTED]` contraseñas, claves de API, códigos de acceso y enlaces a reuniones de Zoom, Meet, Teams o Webex.
- **Identificación de origen**: Migración en base de datos para registrar si una conversación proviene de un `chat` o de `slack`.
- **Modo sin modelo de razonamiento en MCP**: Documentación para usar el servidor MCP configurando únicamente un endpoint de incrustaciones (*embeddings*), dejando el razonamiento en manos de clientes o agentes externos.
- **Reintento de vectores faltantes**: Si la generación de vectores falló durante una importación previa, el sistema ahora detecta las filas sin vector y las completa en importaciones posteriores sin borrar los datos existentes.
- **Correcciones en bases de datos**:
  - En Oracle, rechaza configuraciones de esquemas que solo se diferencien por mayúsculas y minúsculas para evitar sobreescrituras.
  - En Trino, evita que pandas convierta números enteros grandes con valores nulos a decimales (*float64*), previniendo pérdida de precisión.

## Cosas útiles
- **Filtro de seguridad para textos (`redact`)**: En `auto_ontology/conversations/sources/slack.py` hay expresiones regulares listas para copiar y reusar en Python si necesitas detectar y tapar contraseñas, tokens y enlaces privados en mensajes antes de enviarlos a una IA.
- **Arquitectura MCP ligera**: La guía en `docs/mcp.md` explica cómo servir herramientas de catálogo de datos consumiendo solo créditos de *embeddings*, delegando el procesamiento pesado al LLM del usuario.

## Avisos
- **Requisitos de infraestructura**: Requiere bases de datos estructuradas, PostgreSQL para metadatos y almacenamiento vectorial.
- **Costos**: Para que funcione la búsqueda semántica se necesita una clave de API configurada para generar *embeddings* (por ejemplo, servicios de NVIDIA u OpenAI); sin esto, no indexa vectores.
- **Licencia**: Apache-2.0 (código abierto permisivo).

## ¿Sirve para sus proyectos?
No. El proyecto está enfocado en entornos corporativos con grandes almacenes de datos (Oracle, Trino, Data Warehouses) y arquitecturas complejas. Para proyectos personales con APIs gratuitas, bots sencillos o apps web comunes, resulta excesivamente pesado y difícil de mantener. Lo único aprovechable directamente son los patrones de expresiones regulares para limpiar contraseñas.
