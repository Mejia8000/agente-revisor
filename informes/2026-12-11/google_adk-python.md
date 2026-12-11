# google/adk-python

_Se revisaron los cambios: 12 commits, 39 archivos._

EN UNA LÍNEA: Google lanzó la versión 2.16.1 de ADK para Python, una herramienta de código abierto para crear, evaluar y desplegar agentes de inteligencia artificial.

UTILIDAD: alta

## Qué es
- Es un kit de herramientas de código abierto (open-source) escrito en Python.
- Sirve para construir, evaluar y desplegar agentes de IA sofisticados con flexibilidad y control.
- El repositorio tiene 22.623 estrellas.
- La versión revisada es la 2.16.1; la anterior era la 2.16.0.
- Algunos archivos nuevos llevan encabezado de licencia Apache 2.0.
- Suposición: se puede usar, modificar y distribuir libremente (sin confirmar).

## Qué cambió
- Se actualizó la versión de 2.16.0 a 2.16.1.
- Se mejoró la autenticación de herramientas de API: ahora recarga automáticamente certificados mTLS y tokens de cuenta de servicio si recibe un error 401.
- Se agregó soporte para modelos Gemini Live 4 y versiones posteriores.
- Para guardar archivos en GCS (Google Cloud Storage) ahora se requiere gcsfs versión 2026.12.0 o más reciente.
- Se corrigió la escritura de archivos en todos los tipos de buckets de GCS con una sola llamada.
- Se actualizó el modo sandbox de GKE (Kubernetes) para usar k8s-agent-sandbox versión 0.5 o superior.
- Se agregó información de cliente de ADK a los clientes predeterminados de Firestore.
- Se mejoró la búsqueda en memoria para conservar marcas combinantes en palabras (por ejemplo, en tailandés, hindi y otros idiomas).
- Se deprecó la marca `a2a_experimental`; el código advierte que se eliminará en una versión futura.
- Se corrigió que RestApiTool avise al modelo cuando el cuerpo de la respuesta está vacío.
- Se corrigió que los mensajes de A2A que solo tienen metadatos no se pierdan.
- Se agregaron y actualizaron muchas pruebas unitarias.
- Suposición: los cambios de GCS afectan principalmente a buckets de tipo Rapid (sin confirmar).
- Suposición: la versión 2026.12.0 de gcsfs ya está disponible o lo estará (sin confirmar).

## Cosas útiles
- Código abierto en Python que se puede reutilizar en proyectos propios.
- Conector a APIs (RestApiTool) para llamar a servicios web desde un agente.
- Soporte para usar modelos propios o modelos de Google (Gemini).
- Ejemplos de código reutilizables en las pruebas, por ejemplo: cómo ejecutar código en GKE sandbox, cómo guardar artefactos en GCS, cómo usar Firestore para memoria y sesiones, y cómo convertir eventos A2A.
- El propio toolkit ADK es una herramienta gratuita de código abierto.
- Suposición: los ejemplos de las pruebas se pueden copiar directamente a otros proyectos (sin confirmar, pueden necesitar dependencias específicas).

## Avisos
- Requiere Python.
- Para guardar en GCS se debe instalar gcsfs versión 2026.12.0 o superior.
- Para el modo sandbox en GKE se necesita k8s-agent-sandbox versión 0.5 o superior y configuración extra en el cluster (controlador, warm pool, router o gateway).
- Para usar Firestore se necesita instalar google-cloud-firestore.
- La marca `a2a_experimental` está deprecada y se eliminará en una versión futura.
- Algunos archivos nuevos indican licencia Apache 2.0 en sus encabezados.
- Usar servicios de Google (Gemini, Firestore, GCS) puede generar costos según los precios de Google Cloud; el material no detalla esos precios.
- Suposición: el toolkit en sí no tiene costo (sin confirmar).
- Suposición: la licencia completa del repositorio es Apache 2.0 (sin confirmar, solo se ven encabezados en algunos archivos).

## ¿Sirve para sus proyectos?
Sí. Es una herramienta de código abierto en Python que permite crear conectores a APIs, usar modelos propios y construir automatizaciones y apps web con agentes de IA. Sin embargo, algunas funciones avanzadas dependen de servicios de Google Cloud (como Firestore o GCS) que pueden tener costo y requieren configuración adicional.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
