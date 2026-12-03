# NVIDIA/auto-ontology

_Se revisaron los cambios: 3 commits, 10 archivos._

EN UNA LÍNEA: El proyecto NVIDIA/auto-ontology pasó de la versión 1.3.0 a la 1.4.0 con actualizaciones en su programa, su página web y sus archivos de instalación.

UTILIDAD: media

## Qué es
Hechos:
- Es un conjunto de herramientas escrito en Python creado por NVIDIA.
- Sirve para crear capas de razonamiento basadas en grafos sobre datos.
- Permite generar consultas de forma fija y predecible.
- Mejora cómo se recupera el contexto para la inteligencia artificial.
- Hace más explicable el funcionamiento de los modelos de lenguaje y los agentes automáticos.
- El repositorio tiene 19 040 estrellas.
- La versión más reciente es la 1.4.0.

Suposiciones: Ninguna confirmada en el material.

## Qué cambió
Hechos:
- Se subió la versión de 1.3.0 a 1.4.0 en la API, el programa principal, el servidor MCP, el frente visual y los archivos de instalación Helm.
- Se actualizó una herramienta llamada conversor Ossie a una versión nueva de apache/ossie-converters.
- Se actualizaron otros programas necesarios para el programa principal, el servidor MCP y el frente visual por un componente llamado nSpect.
- En el frente visual se actualizaron librerías como cross-spawn (de la versión 7.0.6 a la 7.1.2) y effect (de la 3.20.0 a la 3.22.6).
- En el programa principal se actualizaron librerías de Python como databricks-sql-connector (de 4.4.0 a 4.10.0), thrift (de 0.24.0 a 0.25.0) y mcp (de 1.29.0 a 1.30.0).
- Las imágenes listas para usar ahora llevan la versión 1.4.0.

Suposiciones:
- Que nSpect es parte de este proyecto o está relacionado con él (sin confirmar).
- Que estas actualizaciones corrigen problemas o añaden mejoras (sin confirmar).

## Cosas útiles
Hechos:
- Hay una API pública HTTP que sigue el estándar OpenAPI 3.1.0.
- Hay un servidor MCP para conectar la capa semántica con agentes automáticos.
- Hay archivos de instalación para poner en marcha el programa, un trabajador de carga de datos, el frente visual, una base de datos Postgres con pgvector y una herramienta llamada pgAdmin.
- El código está disponible para copiar y reutilizar.

Suposiciones:
- Que se puede usar sin pagar (sin confirmar).
- Que los ejemplos de código sirven para otros proyectos sin cambios (sin confirmar).

## Avisos
Hechos:
- Se necesita Python versión 3.12 o superior, pero menor a 3.14.
- Se necesita Node.js y el programa pnpm para el frente visual.
- Se necesita una base de datos Postgres con el complemento pgvector.
- Algunas librerías se descargan directamente desde GitHub, no desde una tienda oficial de paquetes.
- El material no menciona el tipo de licencia ni los costos.

Suposiciones:
- Que usar este programa puede tener costos por la infraestructura necesaria, como servidores o bases de datos (sin confirmar).
- Que la licencia permite uso personal o comercial (sin confirmar).
- Que es estable para usar en proyectos reales (sin confirmar).

## ¿Sirve para sus proyectos?
No. Este programa es complejo porque requiere instalar varios servicios al mismo tiempo, como una base de datos especial y un servidor backend, y no parece diseñado para conectores simples a APIs gratuitas ni para modelos propios en proyectos personales. Además, no se confirma que sea gratuito ni que tenga ejemplos fáciles para apps web y automatizaciones sencillas.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
