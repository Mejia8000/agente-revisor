# NVIDIA/auto-ontology

_Se revisaron los cambios: 45 commits, 157 archivos._

EN UNA LÍNEA: Sistema de NVIDIA que ayuda a los agentes de IA a entender la estructura de bases de datos para consultar información de forma precisa.

UTILIDAD: Media

## Qué es
Es una herramienta en Python desarrollada por NVIDIA para conectar modelos de inteligencia artificial con bases de datos relacionales. Su función es crear una "capa de significado" (grafo semántico): cataloga tablas, columnas y relaciones para que un agente de IA pueda generar consultas SQL exactas y fiables (Text-to-SQL) sin inventar nombres ni equivocarse al cruzar datos.

## Qué cambió
En las últimas actualizaciones se incorporaron mejoras importantes:
* **Nuevos conectores de bases de datos:** Ahora permite conectarse de forma nativa a bases de datos Oracle (usando un modo ligero sin controladores pesados) y a Microsoft Fabric (Warehouse y Lakehouse con autenticación de Azure). Con esto ya soporta 12 motores de bases de datos distintos.
* **Seguimiento de cambios en las tablas (desajustes):** Si una tabla o columna cambia de tipo, se renombra o se borra en la base de datos original, el sistema detecta automáticamente que las definiciones aprobadas anteriormente quedaron desactualizadas y las marca como incompatibles.
* **Subida y gestión de transcripciones de chat:** Se añadió una tabla y funciones en la API (`conversation_upload`) para cargar conversaciones, rastrear de qué mensaje exacto proviene cada dato y borrar memorias conversacionales sin dejar restos huérfanos.
* **Nuevo agente interactivo unificado:** Se rediseñó el agente para tareas interactivas (tipo BIRD-Interact). Ahora consulta primero definiciones internas y bases de conocimiento gratuitas antes de preguntarle dudas al usuario o enviar la consulta SQL a evaluar.
* **Reglas de sintaxis SQL específicas:** Se añadieron instrucciones automáticas para que el modelo no se equivoque al redactar SQL para Oracle (usando `FETCH FIRST` en vez de `LIMIT`) o Fabric (usando `TOP`).
* **Correcciones técnicas:** Se corrigió un fallo en PostgreSQL donde los números enteros con valores vacíos (NULL) se convertían por error en decimales, y se actualizaron componentes web (React y Better Auth) por parches de seguridad.

## Cosas útiles
* **Reglas de SQL para prompts (`prompts.py`):** Contiene listas de reglas de sintaxis listas para copiar y pegar en los mensajes de tus propios modelos (para que aprendan a generar SQL válido en dialectos difíciles como Oracle o T-SQL de Fabric).
* **Módulo de posprocesamiento SQL (`sql_postprocess.py`):** Código reutilizable para verificar si una consulta generada por IA realmente corre en la base de datos, corregir ordenamientos y convertir tipos numéricos antes de mostrar el resultado.
* **Conectores para bases de datos:** Código limpio para interactuar con bases de datos usando tiempos límite de seguridad (*timeouts*) y reintentos automáticos.
*(Nota: El repositorio no regala modelos propios ni claves de API; se debe conectar a proveedores de modelos externos o locales).*

## Avisos
* **Requisitos técnicos:** Necesita una base de datos PostgreSQL con la extensión `pgvector` instalada para guardar los datos semánticos y las búsquedas vectoriales.
* **Dependencias opcionales:** La conexión a Microsoft Fabric requiere instalar paquetes adicionales en Python (`pyodbc`, `azure-identity`) y controladores a nivel de sistema operativo (`msodbcsql18`).
* **Costos:** Aunque el framework es abierto, el flujo depende de hacer llamadas constantes a modelos de lenguaje (LLM), lo que consumirá créditos de tu proveedor de IA a menos que uses un modelo local.
* **Licencia:** Código bajo licencia permisiva de código abierto Apache-2.0.

## ¿Sirve para sus proyectos?
**Sí, pero con reservas.**
* **Por qué sí:** Si tienes una aplicación web o automatización donde los usuarios deban hacer preguntas sobre una base de datos en lenguaje cotidiano, este proyecto resuelve el problema más difícil: evitar que la IA alucine tablas y relaciones incorrectas. Puedes extraer módulos útiles como sus conectores o sus prompts para SQL.
* **Por qué con reservas:** Es una infraestructura pensada para nivel empresarial, bastante compleja de configurar (usa Docker, migraciones de base de datos con Alembic, bloqueos y vectorización). Para proyectos personales pequeños con APIs gratuitas, implementar todo el framework puede resultar excesivamente pesado si solo buscas hacer consultas simples.
