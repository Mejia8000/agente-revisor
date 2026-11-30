# NVIDIA/personaplex

_Se leyeron 12,668 de 12,668 líneas de código._

EN UNA LÍNEA: PersonaPlex es un modelo de voz a voz en tiempo real que permite controlar la personalidad y la voz de una conversación con IA.
UTILIDAD: media

## Qué es
Hechos:
- Es un modelo conversacional de voz a voz en tiempo real y full-duplex, lo que significa que ambas personas pueden hablar al mismo tiempo.
- Permite definir un rol o personalidad con una instrucción de texto (prompt) y elegir una voz con un archivo de audio de referencia.
- Está basado en la arquitectura Moshi y usa pesos publicados por NVIDIA en Hugging Face (nvidia/personaplex-7b-v1).
- Incluye código para ejecutar un servidor con interfaz web y un script para procesar archivos de audio sin conexión.
- El código del repositorio tiene licencia MIT; los pesos del modelo tienen licencia NVIDIA Open Model.

Suposiciones:
- Es gratis para cualquier uso, incluido comercial (sin confirmar; depende de los términos de la licencia NVIDIA Open Model).

## Qué hay nuevo
Hechos:
- El prompt del sistema (voz y texto) ahora se mantiene en el contexto durante toda la conversación en lugar de salir de él.
- El prompt también actúa como punto de referencia de atención, lo que permite conversaciones largas y estables sin perder la voz ni el rol.
- La memoria de conversación sigue limitada a una ventana deslizante de los últimos unos 2.5 minutos.
- El prompt del sistema se carga de una sola vez al inicio en lugar de frame por frame.

## Cosas útiles
Hechos:
- Pesos del modelo disponibles en Hugging Face: nvidia/personaplex-7b-v1.
- Voces preempaquetadas: NATF0-3 (mujer natural), NATM0-3 (hombre natural), VARF0-4 y VARM0-4 (voces variadas).
- Ejemplos de instrucciones para asistente, servicio al cliente y conversación casual.
- Script de servidor con interfaz web accesible en localhost:8998.
- Script offline que lee un archivo WAV de entrada y genera un WAV de salida con la respuesta del modelo.
- Ejemplo de despliegue con vLLM-Omni para atender muchas solicitudes al mismo tiempo.
- Opción de descargar capas del modelo a la CPU si la GPU tiene poca memoria (--cpu-offload).

## Avisos
Hechos:
- Requiere instalar la librería de desarrollo Opus (por ejemplo, libopus-dev en Ubuntu).
- Requiere aceptar la licencia del modelo en Hugging Face y configurar un token HF_TOKEN.
- Por defecto usa GPU con CUDA; en CPU solo se recomienda para evaluación sin conexión y puede ser lento.
- El contexto total es de 2048 frames; la memoria útil es de unos 2.5 minutos menos lo que ocupe el prompt del sistema.
- Requiere Python 3.10 o superior y varias librerías de Python (torch, numpy, safetensors, entre otras).
- El código cliente es una aplicación web que usa WebSocket y procesamiento de audio en el navegador.

Suposiciones:
- Funciona igual de bien en tarjetas gráficas que no son NVIDIA (sin confirmar).
- Es fácil de integrar en aplicaciones móviles o de escritorio sin cambios (sin confirmar).

## ¿Sirve para sus proyectos?
Sí, si tienes una GPU compatible y quieres crear un asistente de voz con personalidad propia para proyectos personales o apps web. El código y los pesos están disponibles gratuitamente, y ya incluye una interfaz web lista para usar. No es ideal si solo tienes una computadora sin GPU potente, porque el modelo necesita mucha capacidad de procesamiento para responder en tiempo real.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
