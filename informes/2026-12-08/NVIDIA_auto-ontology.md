# NVIDIA/auto-ontology

_Se revisaron los cambios: 9 commits, 52 archivos._

EN UNA LÍNEA:
Sistema de NVIDIA para conectar bases de datos con inteligencia artificial mediante grafos semánticos, que ahora guarda pruebas de cómo relaciona las tablas y tolera fallos al crear vectores.

UTILIDAD:
Baja

## Qué es
Es un sistema en Python creado por NVIDIA que analiza bases de datos y construye una "capa de significado" (ontología o grafo). Esto ayuda a que los modelos de lenguaje (LLM) y agentes entiendan la estructura de los datos, creen consultas SQL de forma más precisa y justifiquen cómo llegaron a una respuesta.

## Qué cambió
En las últimas actualizaciones se incorporaron los siguientes cambios técnicos:
- **Pruebas en relaciones entre tablas (claves foráneas semánticas):** Ahora se guarda cómo se descubrió cada relación entre columnas (si estaba declarada en la base de datos, si la eligió el modelo, si se confirmó por los valores, etc.), la distancia vectorial, si la unión devolvió filas reales y el razonamiento del modelo.
- **Tolerancia a fallos en textos para vectores (embeddings):** Si un proveedor de vectores rechaza un texto dentro de un lote (errores 400, 413 o 422), el sistema divide el lote a la mitad recursivamente para aislar solo el texto problemático, permitiendo que el resto del lote sí se procese.
- **Corrección en números decimales (SQL a JSON):** Se ajustó la conversión de resultados SQL a JSON para evitar que números decimales muy pequeños (como `3.2e-11`) se conviertan por error en `0.0`.
- **Escritura segura de términos:** El guardado de términos y atributos de una tabla ahora se ejecuta dentro de una transacción atómica y reintenta si ocurre un bloqueo mutuo (*deadlock*) en PostgreSQL.
- **Registro de base de datos en el chat:** Los mensajes de respuesta del asistente y las métricas ahora guardan el nombre exacto de la base de datos sobre la que se ejecutó la consulta.

## Cosas útiles
- **Algoritmo de división de lotes para APIs de vectores:** La función `_embed_around_rejected` en `auto_ontology/utils/embedding.py` es un patrón de código muy útil y reutilizable si usas APIs de embeddings externas que a veces rechazan textos individuales (por longitud o moderación) y quieres evitar que falle todo el lote.
- **Serialización limpia de decimales con pandas:** La función `_records_json` en `auto_ontology/retrieval/text_to_sql/agents/sql_execution.py` muestra cómo convertir tablas de datos a JSON sin perder precisión en decimales pequeños ni generar textos inválidos.

## Avisos
- **Licencia:** Apache-2.0 (código abierto comercialmente usable; visible en los encabezados de los archivos).
- **Complejidad y requisitos:** Requiere infraestructura pesada (PostgreSQL con extensiones, migraciones con Alembic y Prisma, orquestación con Docker Compose o Helm/Kubernetes).
- **Costos de modelos:** Depende fuertemente de llamadas a modelos de lenguaje (LLMs) y modelos de embeddings para clasificar tablas y deducir relaciones, lo que puede consumir saldo de API rápidamente en bases de datos medianas o grandes.
- **Límites de rendimiento:** Procesar bases de datos con muchas tablas puede implicar múltiples llamadas simultáneas y consultas exploratorias directas al motor de base de datos.

## ¿Sirve para sus proyectos?
**No.** 
Aunque trabajes con aplicaciones web o automatizaciones, este framework está diseñado para entornos corporativos con esquemas de datos masivos y complejos. Para proyectos personales con IA gratuita o conectores simples a APIs, esta herramienta añade una capa excesiva de configuración, exige bases de datos PostgreSQL dedicadas para sus metadatos y realiza un consumo elevado de tokens que agotaría rápidamente los límites de cualquier API gratuita. Solo tendría sentido (sin confirmar) si tu proyecto principal fuera construir un motor avanzado de tipo *Text-to-SQL* sobre almacenes de datos complejos.
