# google/adk-recipes

_Se revisaron los cambios: 3 commits, 272 archivos._

EN UNA LÍNEA: Actualización que mitiga fallos de seguridad (SSRF) al descargar documentos e introduce la versión 0.5.0 del agente AQuA con soporte para analizar archivos de trayectorias (formato ATIF).

UTILIDAD: Media

## Qué es
Es un repositorio de Google (`google/adk-recipes`) que contiene ejemplos, patrones de diseño y recetas de código para construir agentes de inteligencia artificial utilizando el *Agent Development Kit* (ADK) de Google. Incluye herramientas como analizadores de documentos masivos y AQuA (*Ambient Quality Agent*), un agente que revisa y evalúa automáticamente la calidad de las conversaciones de otros agentes.

## Qué cambió
* **Protección contra ataques SSRF en descargas:** En el analizador de documentos (`high-volume-document-analyzer`), se añadieron validaciones estrictas para evitar que el servidor descargue enlaces a redes internas o metadatos de la nube (SSRF). Se bloquean direcciones IP privadas, de bucle local (*loopback*) o reservadas, se desactivan las redirecciones automáticas y se sanitiza el parámetro `collection_id` contra rutas maliciosas (como `..`).
* **Lanzamiento de AQuA v0.5.0:**
  * **Soporte para archivos ATIF:** Ahora puede evaluar archivos de trayectoria de agentes en formato ATIF (*Agent Trajectory Interchange Format*) guardados en Google Cloud Storage o en carpetas locales en modo individual (*standalone*).
  * **Muestreo ponderado de sesiones:** Se agregó la opción de priorizar la revisión de conversaciones que hayan mostrado señales de riesgo (errores de herramientas, respuestas cortadas anormalmente, demoras excesivas o consumo alto de tokens).
  * **Modelo para adjuntos:** Se introduce la variable `AQA_ATTACHMENT_MODEL` (por defecto `gemini-4-hydrogen`, modelo interno de Google *[sin confirmar]* o denominación interna de Gemini) para permitirle al revisor consultar detalles de archivos (imágenes, PDFs, audios) vinculados a una sesión.
  * **Corrección de métricas:** Si una rúbrica de evaluación no emite un veredicto ni otorga puntuación numérica, ahora se clasifica correctamente como error (`ERRORED`) en lugar de tomarse erróneamente como aprobada.

## Cosas útiles
* **Función de validación anti-SSRF en Python:** El archivo `process_toolset.py` contiene las funciones `_validate_download_url` e `_is_disallowed_ip` usando las librerías nativas `socket` e `ipaddress`. Este fragmento es 100 % reutilizable para cualquier aplicación web o automatización que deba descargar archivos de URLs provistas por usuarios sin exponer la red interna.
* **Patrón de muestreo de calidad:** La lógica implementada en `sampling.py` para puntuar conversaciones según señales de riesgo (fallos, latencia alta, exceso de tokens) sirve como referencia si quieres auditar los registros (*logs*) de tus propios agentes.

## Avisos
* **Dependencia de Google Cloud:** Gran parte del código de AQuA está diseñado para trabajar con servicios de GCP (BigQuery, Vertex AI, Cloud Storage), lo que puede generar costos si se superan las cuotas de prueba.
* **Modelos comerciales:** Aunque AQuA puede correr en modo *standalone* local, requiere configurar modelos de Vertex AI (como Gemini o Claude) para ejecutar las evaluaciones automáticas.
* **Licencia:** El repositorio utiliza la licencia Apache 2.0 (código abierto permitido para uso personal y comercial).

## ¿Sirve para sus proyectos?
**No** como solución lista para usar, pero **Sí** para extraer código específico. 
* **Por qué no:** Está fuertemente acoplado a la infraestructura empresarial de Google Cloud (BigQuery, Vertex AI y el SDK ADK de Google), lo que no encaja directamente con proyectos personales basados en modelos propios locales o herramientas de IA completamente gratuitas.
* **Por qué sí de forma puntual:** Si construyes apps web o automatizaciones que reciben enlaces y descargan archivos externos, la lógica implementada en este parche para bloquear peticiones a redes internas (anti-SSRF) es excelente, segura y fácil de copiar y pegar en tus proyectos.
