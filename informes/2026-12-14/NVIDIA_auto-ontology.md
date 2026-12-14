# NVIDIA/auto-ontology

_Se revisaron los cambios: 2 commits, 47 archivos._

EN UNA LÍNEA:
Sistema para procesar y construir grafos de conocimiento a partir de conversaciones en segundo plano, con control de bloqueos y limpieza de imágenes en texto.

UTILIDAD:
Baja

## Qué es
Es una plataforma de NVIDIA en Python para crear grafos de conocimiento y capas de razonamiento sobre datos. Su objetivo es ayudar a los modelos de lenguaje (LLM) y agentes a obtener contexto más estructurado y exacto. Cuenta con backend, base de datos relacional, almacenamiento de vectores y una interfaz web de administración.

## Qué cambió
- **Construcción de grafos en segundo plano:** Al subir una conversación, los textos se guardan de inmediato, pero la creación del grafo semántico y sus vectores (proceso que toma varios minutos) ahora corre en segundo plano mediante un planificador (`ConversationGraphScheduler`) que controla cuántas llamadas al modelo se hacen en paralelo.
- **Control de estado y recuperación:** Se agregaron marcas de tiempo y latidos de vida (*heartbeats*) en la base de datos. Si un proceso muere a mitad de camino, otro trabajador puede retomar la tarea cuando expire el tiempo límite.
- **Nuevas rutas en la API:** Se incorporaron puntos de acceso para listar subidas de conversaciones, pedir la reconstrucción de un grafo que falló (`/rebuild`) y obtener códigos de error claros (por ejemplo, saber si un fallo se debe a que el archivo ya existe o a que aún se está procesando).
- **Limpieza de imágenes base64 en texto:** Se añadieron filtros para detectar y reemplazar imágenes codificadas en texto (`data:image/...`) por la etiqueta `[image]`. Esto evita que las APIs de incrustaciones vectoriales (*embeddings*) multimodales fallen por exceso de datos o por rechazar múltiples imágenes en una consulta.
- **Operaciones atómicas:** La edición de zonas (permisos y miembros) ahora se guarda en una sola transacción segura para evitar datos corruptos o cambios a medias si ocurre un fallo.
- **Pantalla de gestión de archivos:** La interfaz web ahora permite subir transcripciones de chat en formato JSON, elegir a qué base de datos asociarlas y ver el estado del procesamiento.

## Cosas útiles
- **Código reutilizable para limpiar texto antes de pasarlo a una IA:** La función `_no_inline_images` en `auto_ontology/utils/embedding.py` contiene expresiones regulares útiles para detectar y quitar cadenas pesadas de imágenes en base64 de cualquier texto antes de mandarlo a una API de IA.
- **Patrón de cola de tareas en SQL:** La función `claim_next_build` en `auto_ontology/dal/conversation_uploads.py` muestra cómo usar `with_for_update(skip_locked=True)` en SQLAlchemy para que varios procesos tomen tareas de una base de datos sin chocarse entre sí.

## Avisos
- **Licencia:** Apache-2.0 (código abierto, permite uso comercial y modificación).
- **Requisitos de infraestructura:** Requiere un sistema complejo con PostgreSQL, base de datos vectorial (como pgvector), soporte para migraciones con Alembic y varios servicios corriendo en paralelo.
- **Límites y consumo:** La generación de grafos requiere muchas llamadas a modelos de lenguaje; si se usan claves de APIs gratuitas, es muy fácil agotar las cuotas rápidamente o recibir errores de saturación (código 429).
- **Riesgos / Hardware:** *(Sin confirmar)* Ejecutar todo el sistema en local con modelos propios probablemente demande equipos con bastante memoria RAM y tarjetas gráficas dedicadas de alta gama.

## ¿Sirve para sus proyectos?
No.
- **Por qué:** Es un sistema empresarial demasiado grande, complejo de configurar y con muchos componentes acoplados (Docker, servicios en segundo plano, bases de datos vectoriales y relacionales). Para proyectos personales ligeros, automatizaciones y apps web sencillas con APIs gratuitas, añade una complejidad innecesaria. Solo tienen utilidad práctica pequeños trucos de su código (como la limpieza de texto antes de generar vectores).
