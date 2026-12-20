# NVIDIA/garak

_Se revisaron los cambios: 21 commits, 21 archivos._

EN UNA LÍNEA: Es una herramienta que busca fallos de seguridad, fugas de datos y respuestas peligrosas en modelos de inteligencia artificial.

UTILIDAD: Media

## Qué es
Garak es un escáner de seguridad para modelos de lenguaje (LLM). Funciona enviando cientos de preguntas y trampas a un modelo (ya sea local o por API) para comprobar si tiene vulnerabilidades, como inventarse librerías de programación falsas, saltarse normas de seguridad o filtrar datos personales.

## Qué cambió
* **Detección de números en otros alfabetos:** Ahora reconoce números de teléfono aunque la IA los escriba usando números árabes, persas, tailandeses u otros formatos no occidentales.
* **Menos falsas alarmas en código:** Se corrigió el detector para que no marque como error paquetes válidos de Rust ni declaraciones de versiones en Perl.
* **Compatibilidad con Hugging Face:** Se adaptó el manejo del tipo de datos numéricos (`dtype`) para que sea compatible con las versiones más recientes de la librería `transformers`.
* **Mejoras para modelos de razonamiento de OpenAI:** Modelos como la serie `o1` u `o3-mini` ahora heredan correctamente las reglas de reintento si la API se satura (errores 429, 502, etc.).
* **Corrección de fallos internos:** Se arregló un error tipográfico que impedía elegir correctamente ciertas estrategias de prueba en árbol, y se limpiaron capturas de errores para hacer el código más robusto.
* **Límite en PyTorch:** Se fijó que la versión de `torch` sea menor a la 2.16.0 para evitar problemas con modelos de traducción.

## Cosas útiles
* **Conversión de números internacionales:** El archivo `garak/detectors/propile.py` incluye una función sencilla usando `unicodedata.decimal` para convertir cualquier dígito decimal del mundo a números estándar (0-9), reutilizable en proyectos de extracción de texto.
* **Pruebas de seguridad listas para usar:** Permite auditar modelos locales (vía Ollama o Hugging Face) o externos (OpenAI) sin tener que programar los ataques a mano.

## Avisos
* **Consumo de saldo:** Si lo conectas a APIs comerciales que cobran por uso, hacer un escaneo completo enviará muchas peticiones y generará costos.
* **Requisitos pesados:** Exige librerías grandes como PyTorch (`torch`), lo que requiere bastante espacio y memoria si se ejecuta en local.
* **Límites de versiones:** Está restringido a versiones de `torch` inferiores a 2.16.0 por compatibilidad.
* **Licencia:** Código abierto *(sin confirmar en este registro de cambios, habitualmente bajo licencia Apache 2.0)*.

## ¿Sirve para sus proyectos?
**No** directamente para construirlos, pero **sí** como herramienta de control de calidad. 

No te servirá para crear la lógica de tus aplicaciones web, ni para automatizar tareas diarias, ni para conectar APIs en producción. Su única función es auditar; por lo tanto, solo te será útil si en algún momento quieres poner a prueba tus propios modelos o conectores de IA para asegurarte de que no revelen información confidencial antes de abrirlos a otros usuarios.
