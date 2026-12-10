# google-gemini/cookbook

_Se revisaron los cambios: 9 commits, 69 archivos._

EN UNA LÍNEA: Correcciones de errores de código, enlaces caídos y ajustes en los ejemplos oficiales para usar la API de Gemini.

UTILIDAD: Media

## Qué es
Es el manual oficial con ejemplos de Google (llamado "Cookbook") que enseña a programar con la inteligencia artificial de Gemini mediante cuadernos interactivos y código listo para usar en Python y JavaScript.

## Qué cambió
* **Corrección en código asíncrono:** Se añadió `await` en llamadas que estaban fallando en ejemplos de LlamaIndex (`aquery`) y en el kit de agentes de Google ADK (`create_session` y `get_session`).
* **Arreglo en cálculo de vectores (embeddings):** En el ejemplo de detección de anomalías, se corrigió la forma de agrupar los datos con `np.stack` para evitar errores al calcular promedios matemáticos.
* **Filtro de citas más preciso:** Se mejoró la función que revisa citas de texto para exigir coincidencias de palabras y números completos, evitando falsos positivos.
* **Archivos y enlaces caídos:** Se reemplazaron enlaces rotos de videos e imágenes de prueba por archivos alojados en los servidores de Google.
* **Nombres de variables y comandos:** Se corrigieron instrucciones de terminal que tenían nombres de archivos desactualizados y se estandarizó el uso de la variable `GEMINI_API_KEY`.
* **Corrección de erratas:** Se arreglaron textos repetitivos y faltas de ortografía en decenas de cuadernos.

## Cosas útiles
* **Ejemplos de código para copiar:** 
  * Conexión asíncrona a bases de datos vectoriales usando LlamaIndex y Chroma (`Gemini_LlamaIndex_QA_Chroma_WebPageReader.ipynb`).
  * Código para validar si la IA inventó o citó fielmente un texto (`Citation_Faithfulness_Check.ipynb`).
  * Conexión en tiempo real por voz y video mediante WebSockets (`Get_started_LiveAPI.py` y `fastrtc_ui.py`).
* **Herramientas:** Funciona con la API de Google Gemini (que ofrece acceso gratuito para pruebas mediante Google AI Studio).

## Avisos
* **Clave obligatoria:** Todos los ejemplos requieren conseguir y configurar una clave de API (`GEMINI_API_KEY`).
* **Costos y límites:** Aunque la API tiene un plan gratuito en Google AI Studio, algunos ejemplos mencionan Google Cloud Platform (GCP); si se vincula una tarjeta de crédito o se superan los límites de peticiones por minuto, podrían aplicarse cobros (*sin confirmar* si el usuario tiene cuenta gratuita estándar o de pago).
* **Dependencias:** Varios ejemplos requieren instalar librerías externas de Python como LlamaIndex, ChromaDB o WebSockets.

## ¿Sirve para sus proyectos?
**Sí.** Es muy útil si vas a crear conectores a la API gratuita de Gemini, automatizaciones o aplicaciones web. Al ser la guía oficial de Google, te da el código base exacto para interactuar con sus modelos de lenguaje, visión y audio, y las últimas correcciones aseguran que los ejemplos no fallen al ejecutarlos de forma asíncrona.
