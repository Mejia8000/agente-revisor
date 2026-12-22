# NVIDIA/auto-ontology

_Se revisaron los cambios: 4 commits, 42 archivos._

EN UNA LÍNEA: NVIDIA actualizó su plataforma de ontologías añadiendo un conector genérico ODBC, extracción de valores mediante IA desde descripciones, mayor seguridad en credenciales y soporte para Redshift.
UTILIDAD: Baja

## Qué es
Es un marco de trabajo (*framework*) en Python desarrollado por NVIDIA para construir capas de datos semánticas basadas en grafos. Su objetivo es ayudar a modelos de inteligencia artificial (LLMs) y agentes a entender la estructura de bases de datos empresariales, generar consultas SQL automáticas y recuperar contexto de forma explicable.

## Qué cambió
En las últimas actualizaciones se incorporaron cuatro cambios principales:
* **Conector genérico ODBC:** Permite conectar cualquier base de datos que disponga de controlador ODBC (por ejemplo SQLite, Virtuoso, MySQL, etc.). El sistema lee nombres de tablas, columnas, claves primarias y foráneas directamente del controlador sin requerir código específico por motor.
* **Extracción de ejemplos desde descripciones:** Se agregó una opción (desactivada por defecto, `description_sample_values_enabled`) para que el modelo de lenguaje identifique ejemplos o valores posibles escritos dentro de la descripción textual de una columna (por ejemplo: *"Valores posibles: Menor, Grave"*). Los guarda como muestras y limpia ese texto de la descripción, evitando hacer consultas pesadas de muestreo a la base de datos real.
* **Seguridad en el cambio de servidores:** Si se edita una conexión existente y se altera el servidor, puerto o usuario, el sistema exige escribir la contraseña nuevamente en lugar de reutilizar la guardada. Esto evita que alguien intente redirigir la conexión a un servidor externo malicioso para capturar credenciales.
* **Ajuste en PostgreSQL y compatibilidad con Redshift:** Se reescribieron las consultas internas de claves usando `generate_series` en lugar de `LATERAL unnest`, ya que Amazon Redshift comparte protocolo con Postgres pero no admite esa sintaxis.

## Cosas útiles
* **Ejemplo de limpieza y tipado de texto (`auto_ontology/semantic/description_values.py`):** Las funciones `strip_value_text` y `typed_values` muestran cómo quitar fragmentos exactos de texto detectados por IA sin dañar la puntuación circundante, y cómo convertir cadenas numéricas a tipos reales en Python.
* **Patrón de seguridad para APIs (`auto_ontology/server/connections/service.py`):** Código reutilizable para comparar qué campos de una conexión cambian el destino de red y bloquear la reutilización accidental de secretos.
* **Conector ODBC unificado (`auto_ontology/connectors/odbc.py`):** Un ejemplo completo de cómo manejar `pyodbc` con límites de tiempo (*timeouts*) con cancelación de hilos, serialización para evitar problemas de concurrencia y mapeo de dialectos SQLglot.

## Avisos
* **Requisitos del sistema:** Para usar ODBC se necesita instalar dependencias del sistema operativo (`unixodbc` o `iodbc`), controladores propios de cada motor y la librería opcional `pyodbc` (versión 5.5.0 o superior). Viene desactivado por defecto en Docker (`WITH_ODBC=false`).
* **Costos y límites de IA:** Las funciones semánticas, detección de claves foráneas y extracción de descripciones dependen de llamadas a modelos LLM, lo que consumirá créditos de API o recursos de cómputo.
* **Riesgo en datos:** La opción de extraer valores desde descripciones modifica y recorta permanentemente el texto descriptivo en el catálogo (incluso si estaba marcado como verificado manualmente).
* **Modo solo lectura no garantizado:** El conector ODBC marca el modo de solo lectura como consultivo; no garantiza que el motor de base de datos impida escrituras si el controlador ignora la opción.

## ¿Sirve para sus proyectos?
No.
* **Por qué:** La herramienta está orientada a la gestión de datos empresariales a gran escala (almacenes de datos corporativos, gobernanza y grafos de conocimiento complejos). Para proyectos personales con APIs gratuitas, modelos propios locales, aplicaciones web convencionales o automatizaciones ligeras, esta solución agrega demasiada complejidad de infraestructura (servicios Docker pesados, bases de datos intermedias y llamadas constantes a modelos de lenguaje avanzados para perfilar esquemas).
