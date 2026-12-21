# NVIDIA/auto-ontology

_Se revisaron los cambios: 2 commits, 5 archivos._

EN UNA LÍNEA: NVIDIA actualizó Auto Ontology, un framework Python para grafos semánticos, para manejar mejor enteros en MySQL y validar relaciones entre tablas.

UTILIDAD: media

## Qué es
Auto Ontology es un framework de NVIDIA escrito en Python. Sirve para crear capas de razonamiento basadas en grafos sobre datos. Ayuda a generar consultas determinísticas, recuperar mejor contexto y hacer más explicable la IA en flujos de trabajo con modelos de lenguaje y agentes. El repositorio tiene 20 644 estrellas.

## Qué cambió
Se muestran dos commits con cambios de código y pruebas:

1. Conector de MySQL (`auto_ontology/connectors/mysql.py`):
   - Se agregó una función `_frame` que convierte los resultados de MySQL a tablas de pandas.
   - Cuando una columna es entera y tiene valores nulos, pandas normalmente la convierte a decimal y puede redondear identificadores muy grandes (mayores a 2^53). Este cambio evita eso y conserva los enteros exactos.
   - Se agregaron pruebas unitarias para este comportamiento.

2. Tablas semánticas (`auto_ontology/semantic/extension_tables.py`):
   - Se agregó una regla para decidir si una tabla puede ser "padre" de otra.
   - Se rechaza una coincidencia por nombre si la clave de la tabla hija nombra su propia entidad y no la del padre, a menos que haya evidencia de que los valores coinciden.
   - Ejemplo del material: `driverStandingsId` sobre `drivers.driverId` se rechaza; `customer_id` sobre `customers.id` se acepta.
   - Se agregaron pruebas para estos casos.

## Cosas útiles
Código de Python que se puede reutilizar:
- Función `_frame` en el conector MySQL para conservar enteros exactos en DataFrames de pandas.
- Función `_key_names_parent_entity` para validar relaciones entre tablas en grafos semánticos.
- Ejemplos de pruebas con `pytest` para MySQL y para selección de tablas padre.
El material no menciona modelos de IA, APIs gratuitas ni herramientas específicas aparte del propio framework.

## Avisos
Requisitos confirmados en el material:
- Se necesita Python y MySQL para usar el conector modificado.
- Se usa la librería `mysql.connector`.
- Algunas pruebas requieren una base de datos MySQL real (están marcadas para no ejecutarse por accidente).

Sin confirmar (suposiciones):
- Que este cambio evite errores reales en aplicaciones (no se muestran datos de producción).
- Que la licencia de NVIDIA permita uso gratuito en proyectos personales (no se incluye la licencia en el material).
- Que no haya costos ocultos al usar este framework con servicios de NVIDIA.
- Que funcione con todas las versiones de MySQL y pandas.

## ¿Sirve para sus proyectos?
Sí, con condiciones. Sirve si sus proyectos personales, apps web o automatizaciones usan MySQL y necesitan leer identificadores grandes sin errores de redondeo, o si construyen grafos de conocimiento con IA. No sirve si solo conectan APIs REST y no usan bases de datos relacionales ni capas semánticas sobre grafos.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
