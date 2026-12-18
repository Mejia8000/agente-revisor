# NVIDIA/auto-ontology

_Se revisaron los cambios: 2 commits, 9 archivos._

EN UNA LÍNEA: NVIDIA lanzó la versión 1.5.0 de Auto Ontology, pero los cambios mostrados son solo actualizaciones de número de versión en archivos de configuración.
UTILIDAD: media

## Qué es
Hechos:
- Auto Ontology es un framework de Python creado por NVIDIA.
- Sirve para crear capas de razonamiento semántico basadas en grafos sobre datos.
- Permite generar consultas de forma determinista, mejorar la recuperación de contexto y hacer la IA más explicable en flujos de trabajo con modelos de lenguaje y agentes.
- El repositorio tiene 20 458 estrellas.
- Incluye un servidor FastAPI, un trabajador de ingestión, una interfaz Next.js, Postgres con pgvector y pgAdmin.
- Tiene un servidor MCP para conectar la capa semántica con herramientas de agentes.

Suposiciones:
- Que sea una herramienta gratuita para uso personal: sin confirmar.
- Que funcione con modelos propios o conectores a APIs sin costo: sin confirmar.

## Qué cambió
Hechos:
- Se actualizó la versión de 1.4.0 a 1.5.0.
- Los archivos modificados son solo de configuración y versión: documentación de la API, paquete del frontend, gráficos de instalación Helm, valores de instalación, servidor MCP y archivos de dependencias del servidor.
- No se muestran cambios en funciones, código de ejemplo ni nuevas características en este material.

Suposiciones:
- Que la versión 1.5.0 incluya mejoras o correcciones de errores: sin confirmar.

## Cosas útiles
Hechos:
- Hay código de servidor en Python y una interfaz en Next.js.
- Existe un archivo OpenAPI que describe la API pública.
- Hay un servidor MCP listo para usar con agentes.

Suposiciones:
- Que haya ejemplos de código listos para reutilizar en proyectos personales: sin confirmar.
- Que las APIs o modelos asociados sean gratis: sin confirmar.

## Avisos
Hechos:
- El servidor requiere Python 3.12 o superior, pero menor a 3.14.
- Depende de duckdb versión 1.5.5 o superior.
- La instalación con Helm usa imágenes de NVIDIA en nvcr.io.
- Se menciona Postgres con pgvector y pgAdmin como parte del sistema.

Suposiciones:
- Que se necesite pagar por usar las imágenes o el software de NVIDIA: sin confirmar.
- Que no haya límites de uso ni costos ocultos: sin confirmar.
- Que sea fácil de instalar en una computadora personal sin conocimientos avanzados: sin confirmar.

## ¿Sirve para sus proyectos?
No. Basándose solo en este material, no se puede afirmar que sirva para proyectos personales con IA gratis, apps web o automatizaciones: solo se muestra un cambio de número de versión, no hay ejemplos de código, modelos ni APIs gratis, y no se confirma que sea gratuito ni sencillo de usar en proyectos personales.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
