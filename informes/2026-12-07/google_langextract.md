# google/langextract

_Se revisaron los cambios: 1 commits, 1 archivos._

EN UNA LÍNEA: Librería de Python para extraer datos estructurados de textos mediante IA, que actualizó una prueba interna de la API de OpenAI.

UTILIDAD: Baja

## Qué es
Es una biblioteca en Python desarrollada para tomar texto normal y sin formato (como un documento o un mensaje) y extraer de él información ordenada y estructurada usando modelos de lenguaje (LLM). También permite ver de qué parte exacta del texto se sacó cada dato y ofrece gráficos interactivos.

## Qué cambió
El cambio afectó únicamente a un archivo de pruebas internas (`tests/test_live_api.py`):
* En una prueba que extrae datos médicos usando reglas estrictas con OpenAI, se configuró el nivel de razonamiento en bajo (`reasoning_effort: "low"`) y se subió el límite de salida a 1024 tokens.
* Se eliminó el parámetro de temperatura en esa prueba, ya que OpenAI da error si se envía temperatura junto con el modo de razonamiento activado.
* Según los comentarios del código, sin razonamiento (`reasoning_effort="none"`), la API a veces fallaba y devolvía resultados vacíos.

## Cosas útiles
* **Ejemplo práctico de configuración para OpenAI:** Muestra la sintaxis para usar modelos de razonamiento de OpenAI sin que fallen: usar `"reasoning_effort": "low"` y no enviar `"temperature"`.

## Avisos
* **Requiere Python:** Es una librería para programadores en este lenguaje.
* **Costos:** La prueba modificada depende de la API de OpenAI y una clave privada (`OPENAI_API_KEY`), lo cual conlleva cobros por consumo.
* **Límites/Riesgos:** La propia nota del código advierte que usar esquemas estrictos sin razonamiento en OpenAI provocaba respuestas vacías de manera intermitente.
* **Licencia:** No se especifica en este cambio (sin confirmar).

## ¿Sirve para sus proyectos?
**Sí.** 
* **Por qué:** La herramienta principal es útil para automatizaciones y aplicaciones web que necesiten leer textos largos y convertirlos en datos limpios (como rellenar formularios o bases de datos). 
* **Para IA gratis:** Aunque el cambio de hoy toca OpenAI (de pago), la librería general puede ser útil si permite conectarse a modelos locales o APIs gratuitas (compatibilidad con modelos gratuitos: *sin confirmar* en este fragmento). La actualización en sí no añade funciones nuevas para el usuario final, solo corrige un test.
