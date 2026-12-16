# NVIDIA/auto-ontology

_Se revisaron los cambios: 81 commits, 87 archivos._

EN UNA LÍNEA: NVIDIA/auto-ontology es un framework Python de código abierto para crear capas de razonamiento semántico basadas en grafos sobre datos, con conectores a bases de datos, exploración de grafos y notas de conversación para flujos de IA.

UTILIDAD: alta

## Qué es
- Auto Ontology es un framework Python que construye capas semánticas basadas en grafos sobre datos.
- Permite generación de consultas determinística, mejor recuperación de contexto y IA más explicable para flujos de trabajo con LLM y agentes.
- El repositorio es NVIDIA/auto-ontology y tiene 20 335 estrellas.
- El código lleva cabeceras SPDX con licencia Apache-2.0.
- Incluye conectores a bases de datos relacionales y a Databricks.
- Incluye una parte de frontend en TypeScript/React para explorar grafos de datos y términos.
- Requiere Python, Node.js, pnpm y PostgreSQL (se ve en los archivos de integración continua y en el código).

## Qué cambió
- Exploración de grafos: columnas y atributos se mantienen cerca de su elemento dueño; las leyendas se ocultan cuando el lienzo está lleno; se cuenta el nodo y su leyenda al juzgar el llenado; se muestra la tabla y el tipo de dato de una columna; los pop-ups se abren como tarjetas acopladas o modales según el caso; se reinician los tipos ocultos al cambiar de capa.
- Se agregó soporte para registrar columnas de partición de tablas en el catálogo (campo `partition_columns` en `catalog_table`), con migración de Alembic (revisión `16e650fb237e`).
- El conector de Databricks lee columnas de partición desde `DESCRIBE TABLE EXTENDED` y desde `partition_index` de `information_schema`.
- Se agregó "conversation digest": notas fechadas sobre tramos de transcripciones, con árbol de resumen y herramientas de esquema para conversaciones.
- Se corrigió el reintento del error 502 Bad Gateway como error transitorio.
- Las descripciones de texto a SQL se volvieron configurables.
- Se simplificaron las interacciones y la carga masiva en Exploración.
- Frontend: botones de deshacer y rehacer, nuevos iconos, popovers que siguen al elemento que los abrió, alertas de encabezado, diagramas de relación, tarjetas de información de atributos y carga diferida de cargador.
- Se agregó la bandera `conversation_briefing_enabled` (activada por defecto) para escribir notas de conversación y ofrecer al agente herramientas de listado de temas, esquema y notas.
- La API de exploración de grafos ahora devuelve `has_more_nodes` para saber si el grafo fue truncado.
- Se agregaron pruebas para columnas de partición, digest de conversación, inventario y esquema de conversaciones.

## Cosas útiles
- Código Python reutilizable: conectores SQL y Databricks, funciones de extracción de catálogo, almacenamiento de columnas de partición y construcción de digest de conversación.
- Ejemplos de código: pruebas automatizadas para particiones, digest, inventario y esquema.
- APIs de exploración de grafos (capa de datos y capa semántica) con paginación y detección de truncamiento.
- Herramientas para el agente: listar temas de conversaciones, ver esquema de conversaciones y leer notas fechadas.
- Uso de un cliente de modelo de lenguaje configurable (temperatura 0.0, hasta 4096 tokens) para escribir notas; el modelo concreto no se especifica en el material.
- Repositorio bajo licencia Apache-2.0 (código gratuito para usar y reutilizar).
- Componentes de frontend reutilizables: tarjetas de información, diagramas de relación, controles de deshacer/rehacer y cargadores diferidos.

## Avisos
- Requisitos: Python, Node.js, pnpm y PostgreSQL.
- Licencia: Apache-2.0.
- Costos: el uso del modelo de lenguaje para notas de conversación depende del proveedor configurado y puede tener costo; no está garantizado que sea gratis.
- Límites: el grafo de exploración tiene un tope de nodos (por defecto 500); cuando se supera, se marca `has_more_nodes` y se trunca.
- Algunos datos se tratan como "pistas" (hints): si falla la lectura de columnas de partición, la ingesta no se detiene y se conserva lo almacenado anteriormente.
- Cambios en la base de datos requieren aplicar la migración de Alembic correspondiente.
- Se asume que se tiene acceso a una base de datos compatible y credenciales válidas (sin confirmar qué bases de datos específicas funcionan además de las mencionadas).

## ¿Sirve para sus proyectos?
Sí. Sirve para proyectos personales con IA gratis (conectores a APIs, modelos propios), apps web y automatizaciones, porque es de código abierto, tiene conectores a bases de datos, APIs de exploración de grafos, ejemplos de código y componentes de frontend reutilizables. No obstante, algunas funciones dependen de PostgreSQL y de un proveedor de modelo de lenguaje que podría tener costo, y el frontend requiere Node.js y pnpm.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
