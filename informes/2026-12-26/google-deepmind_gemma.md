# google-deepmind/gemma

_Se leyeron 15,000 de 40,999 líneas de código. (límite de 15,000; súbalo en fuentes.json)_

EN UNA LÍNEA: Gemma es una librería gratuita de Google DeepMind para usar y ajustar modelos de lenguaje grandes que pueden leer texto, imágenes y audio.
UTILIDAD: media

## Qué es
Hechos:
- Es un paquete de Python llamado `gemma`, versión 4.1.0.
- Lo creó Google DeepMind y está basado en la tecnología de Gemini.
- Sirve para usar y ajustar (entrenar de nuevo) modelos Gemma, en versiones 2, 3, 3n y 4.
- Funciona con JAX en computadoras con CPU, GPU o TPU.
- Los modelos más nuevos aceptan imágenes y audio.
- Incluye ejemplos de código para charlar, ajustar modelos con LoRA, clasificar textos, traducir y usar herramientas externas.
- Su licencia es Apache 2.0.
- El archivo README dice que no es un producto oficial de Google.

Suposiciones:
- Que se puede descargar y usar sin pagar (sin confirmar).

## Qué hay nuevo
Hechos:
- Soporte para Gemma 4, incluyendo un modelo de difusión llamado DiffusionGemma.
- Entrada de audio en Gemma 4.
- Ajuste eficiente con LoRA y cuantización para ocupar menos memoria.
- Conexión a herramientas externas mediante MCP.

Suposiciones:
- Que Gemma 4 es la versión más avanzada disponible (sin confirmar).

## Cosas útiles
Hechos:
- Modelos disponibles: Gemma 2 (2B, 9B, 27B), Gemma 3 (270M, 1B, 4B, 12B, 27B), Gemma 3n (E2B, E4B) y Gemma 4 (E2B, E4B, 26B A4B, 31B).
- Código gratis para instalar con `pip install gemma`.
- Ejemplos reutilizables en la carpeta `examples/`: `ChatSampler` para conversación, `Seq2SeqTask` para ajuste, `LoRA` para ajustar solo parte del modelo, `ToolSampler` para usar herramientas.
- Colabs y tutoriales en la documentación oficial.

Suposiciones:
- Que todos los modelos se pueden descargar gratis desde Google Cloud (sin confirmar).

## Avisos
Hechos:
- Requiere Python 3.12 o superior.
- Hay que instalar JAX por separado antes de usar la librería.
- Para GPU se recomiendan al menos 8 GB de memoria en la tarjeta para el modelo de 2B y 24 GB para el de 7B.
- Los pesos y tokenizadores se descargan desde rutas de Google Cloud Storage (`gs://...`).
- El código y la documentación están en inglés.
- Se necesitan conocimientos avanzados de Python y aprendizaje automático.
- Depende de librerías adicionales como `kauldron`, `optax`, `tensorflow-cpu`, `fastmcp` y `mcp`.

Suposiciones:
- Que se necesita una tarjeta gráfica cara para obtener buenos resultados (sin confirmar como regla absoluta).

## ¿Sirve para sus proyectos?
No. Está escrito en inglés y requiere conocimientos avanzados de programación y una tarjeta gráfica potente, por lo que no es adecuado para proyectos personales sencillos, apps web ni automatizaciones si no sabes inglés ni tienes ese hardware.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
