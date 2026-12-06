# NVIDIA/auto-ontology

_Se revisaron los cambios: 25 commits, 208 archivos._

EN UNA LÍNEA: Actualización centrada en evitar que la IA genere consultas SQL vacías sin tablas reales, mejoras al analizar alias de SQL y rediseño visual de la interfaz.

UTILIDAD: Media

## Qué es
Es un sistema en Python creado por NVIDIA para conectar modelos de inteligencia artificial con bases de datos. Crea una "capa de razonamiento" (usando grafos y conceptos de negocio) para que los agentes de IA puedan generar consultas SQL precisas, entender el contexto de las tablas y explicar sus respuestas. Incluye tanto el motor de análisis como una interfaz web completa.

## Qué cambió
En las últimas 25 modificaciones se realizaron los siguientes cambios:
* **Prevención de SQL estático:** Se añadió un módulo (`replayable.py`) que detecta cuando una búsqueda previa en la base de datos no dio resultados. Si la IA intenta entregar como respuesta final una consulta fija (por ejemplo, `SELECT NULL` sin consultar tablas), el sistema la rechaza para forzar a que escriba una consulta real que funcione en el futuro cuando sí haya datos nuevos. Si se confirma como respuesta fija, queda registrada como una simple "observación".
* **Corrección de alias en SQL:** En `sqlglot_extractor.py`, se solucionó un error donde alias repetidos (como usar `t` en dos subconsultas distintas) hacían que el sistema asociara columnas a la tabla equivocada. Ahora los alias se analizan según su bloque específico.
* **Lectura de tablas mejorada:** Se ajustaron las expresiones regulares para permitir descripciones de tablas largas que incluyan comas y saltos de línea sin romper la detección de columnas.
* **Control de tiempo para NVIDIA:** Ahora se pasa el parámetro de tiempo de espera (`timeout`) al cliente de conexión con modelos de `ChatNVIDIA`.
* **Interfaz web y ajustes:**
  * Se añadió una página para gestionar "Grupos" de usuarios.
  * Se incorporó una pantalla para cambiar temas de color (Lime, Sushi, Lagoon, Waterfall, etc.).
  * Se renovaron múltiples iconos y componentes visuales (botones, casillas de verificación, conmutadores) adaptados al sistema de diseño de NVIDIA.
  * Se añadieron filtros por autor y opciones de ordenación (por nombre o fecha) en la lista de etiquetas (*tags*).
  * Se agregó una animación de confeti al certificar términos o tablas.

## Cosas útiles
* **Detector de consultas SQL vacías o sin tablas (`replayable.py`):** Código en Python que usa la librería abierta `sqlglot` para verificar si un SQL generado por un LLM realmente lee tablas o si solo devuelve valores constantes. Es reutilizable para cualquier proyecto de Text-to-SQL.
* **Mapeo de alias SQL por bloques (`_build_scoped_alias_maps`):** Función útil para inspeccionar y desarmar sentencias SQL complejas sin confundir tablas temporales con tablas reales.
* **Librerías gratuitas:** Todo el análisis SQL interno depende de `sqlglot` (librería gratuita de Python).

## Avisos
* **Licencia:** Código abierto bajo licencia Apache-2.0.
* **Costos:** El repositorio es gratuito, pero para que razone y conteste preguntas necesita conectarse a modelos de lenguaje (APIs que pueden tener costo o modelos locales si tienes hardware suficiente).
* **Requisitos y complejidad:** No es un script pequeño; requiere un entorno completo de Python para el backend y Node.js/Next.js para la interfaz web, además de bases de datos conectadas.

## ¿Sirve para sus proyectos?
**No** para instalarlo completo, pero **Sí** para copiar partes de su código.
* **Por qué:** Si trabajas en proyectos personales ligeros, automatizaciones o apps web sencillas, montar toda la infraestructura de *Auto Ontology* resulta demasiado complejo y pesado. Sin embargo, si estás creando una app web o automatización que genere SQL con IA, te conviene revisar y copiar los archivos de validación de SQL (`replayable.py` y `sqlglot_extractor.py`), ya que resuelven de forma gratuita problemas comunes donde la IA inventa consultas o devuelve resultados fijos que fallan en producción.
