# NVIDIA/auto-ontology

_Se revisaron los cambios: 32 commits, 105 archivos._

EN UNA LÍNEA: Auto Ontology es un framework de Python de NVIDIA que crea capas de razonamiento basadas en grafos sobre datos para mejorar respuestas de IA con SQL y agentes.

UTILIDAD: media

## Qué es
- Hecho: Es una biblioteca de Python de código abierto (licencia Apache-2.0) de NVIDIA para construir ontologías semánticas a partir de esquemas, metadatos e historial de consultas.
- Hecho: Sirve como capa de razonamiento para modelos de lenguaje y agentes, generando consultas SQL deterministas y devolviendo los pasos de cada respuesta.
- Hecho: Tiene 20,730 estrellas en el repositorio.
- Hecho: Se conecta a bases de datos mediante conectores; el diagrama de arquitectura menciona 13 conectores.
- Hecho: Se puede usar con MCP, CLI y API REST.
- Hecho: Es compatible con Apache Ossie para importar y exportar modelos semánticos.
- Hecho: El primer caso de uso es analítica estructurada (texto a SQL).
- Suposición: Es adecuado para proyectos personales gratuitos (sin confirmar).
- Suposición: Los puestos #1 en BEAVER y #2 en BIRD-Interact significan que funciona mejor que otras herramientas en uso real (sin confirmar).

## Qué cambió
- Hecho: Se agregó autenticación entre el gateway y los servicios backend mediante AUTH_SECRET (archivo gateway_auth.py nuevo).
- Hecho: El agente solo puede ejecutar consultas SQL de solo lectura (SELECT); se rechazan escritura, borrado y cambios de estructura.
- Hecho: Se detectan conflictos entre la pregunta del usuario y la evidencia suministrada antes de responder.
- Hecho: PostgreSQL ahora lee comentarios de tablas y columnas (COMMENT ON) como descripciones del catálogo.
- Hecho: Se verifican valores únicos en toda la tabla, no solo en una muestra inicial.
- Hecho: Se mantienen valores de ejemplo largos cuando una columna tiene valores repetidos.
- Hecho: Se eliminó el uso de tokens SSO bearer en el frontend y se quitó la librería jose.
- Hecho: El frontend envía un token de gateway con cada llamada al backend.
- Suposición: Estos cambios hacen que el sistema sea más seguro para uso empresarial (sin confirmar).

## Cosas útiles
- Hecho: Código de ejemplo para conectar a PostgreSQL, MySQL, SQLite, Databricks, Fabric y otros.
- Hecho: Ejemplo de consulta SQL y pasos en el README (pregunta sobre ingresos de un producto).
- Hecho: Repositorio relacionado auto-ontology-eval para medir precisión con y sin la ontología.
- Hecho: Licencia Apache-2.0 (gratis para usar, modificar y distribuir).
- Hecho: Soporta endpoints compatibles con OpenAI y NVIDIA NIM.
- Hecho: Ejemplos de integración con otras herramientas de NVIDIA en agent-knowledge-foundation-examples.
- Suposición: Los ejemplos de código se pueden reutilizar sin cambios importantes en otros proyectos (sin confirmar).

## Avisos
- Hecho: Requiere Docker con Compose v2, uv y una clave de API de NVIDIA (nvapi-...) de build.nvidia.com para la guía de inicio rápido.
- Hecho: Requiere Postgres con pgvector y varios servicios en puertos 3000, 3001, 3002, 3003 y 5050.
- Hecho: Es necesario definir AUTH_SECRET (una cadena larga y aleatoria) para que los servicios arranquen.
- Hecho: Los puertos 3001 y 3002 deben ir en una red privada.
- Hecho: La licencia es Apache-2.0.
- Hecho: El agente solo acepta consultas de solo lectura; no puede modificar datos.
- Hecho: Algunos conectores y funciones (como predicciones con KumoRFM) son opcionales.
- Suposición: Puede tener costos asociados al usar claves de API de NVIDIA o modelos externos (sin confirmar).
- Suposición: La curva de aprendizaje es alta porque es un sistema empresarial con muchos componentes (sin confirmar).

## ¿Sirve para sus proyectos?
No. Razón: Está diseñado para entornos empresariales con infraestructura propia (Docker, Postgres con pgvector, claves de API de NVIDIA y varios servicios). Para proyectos personales con IA gratis, conectores a APIs y automatizaciones simples puede ser demasiado pesado y requiere recursos que no siempre están disponibles. Solo sirve si se necesita una capa semántica avanzada sobre bases de datos SQL y se cuenta con la infraestructura requerida.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
