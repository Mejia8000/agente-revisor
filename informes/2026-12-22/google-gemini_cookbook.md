# google-gemini/cookbook

_Se revisaron los cambios: 2 commits, 10 archivos._

EN UNA LÍNEA: Correcciones en las guías oficiales de Gemini para ejecutar llamadas directas y para calcular con precisión los costos incluyendo el texto de razonamiento interno.

UTILIDAD: Media

## Qué es
Es un repositorio de Google con recetas, ejemplos prácticos y guías en libretas de código (Jupyter Notebooks) que enseñan cómo conectar e interactuar con la API de los modelos Gemini.

## Qué cambió
- **Cálculo de costos más exacto:** Se actualizó el cuaderno de estimación de gastos para sumar los tokens de razonamiento (`thoughts_token_count`) junto a las respuestas visibles. Ambos cuentan como tokens de salida al calcular el precio.
- **Corrección en comandos de terminal:** En las guías que usan llamadas directas por comandos (REST), se añadió la instrucción `os.environ['MODEL_ID'] = MODEL_ID` para que las celdas de consola puedan reconocer el modelo elegido.
- **Arreglo de formato:** Se corrigió un error en el cuaderno de seguridad (`Safety_REST.ipynb`), sustituyendo números internos por los nombres de configuración oficiales en formato JSON (`"HARM_CATEGORY_HARASSMENT"` y `"BLOCK_NONE"`).

## Cosas útiles
- **Función para calcular gasto de tokens:** Código en Python reutilizable (`_output_tokens` y `estimate_cost`) para medir el consumo real de la API de Gemini, contemplando el razonamiento interno de los modelos.
- **Plantillas de conexión REST:** Ejemplos para interactuar con Gemini enviando audio, video, instrucciones del sistema o solicitando respuestas en formato JSON sin depender de librerías externas complejas.

## Avisos
- **Costos y cuotas:** Si usas modelos que "piensan" antes de responder, esos tokens internos consumen tu saldo o tu límite de cuota igual que el texto final visible.
- **Requisitos:** Necesitas registrarte para obtener una clave de API (API Key) de Google Gemini y tener un entorno con Python para correr los cuadernos.
- **Licencia:** Es un recetario público de Google (licencia exacta del repositorio *sin confirmar* en este fragmento).

## ¿Sirve para sus proyectos?
Sí. Te sirve como catálogo de referencia y código listo para copiar y pegar en tus conectores de API, aplicaciones web y automatizaciones, especialmente si quieres integrar Gemini y necesitas llevar un control exacto del consumo de tokens en tus proyectos.
