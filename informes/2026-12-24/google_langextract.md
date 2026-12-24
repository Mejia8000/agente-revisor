# google/langextract

_Se revisaron los cambios: 2 commits, 5 archivos._

EN UNA LÍNEA: Se corrigen fallos de conexión al usar modelos locales gratuitos en Ollama y se retira un parámetro incompatible al consultar modelos de OpenAI.

UTILIDAD: Alta

## Qué es
Es una librería de Python desarrollada por Google para extraer información organizada y estructurada (como tablas o datos específicos) a partir de texto desordenado usando inteligencia artificial, indicando con precisión de qué parte del texto se obtuvo cada dato.

## Qué cambió
- **Mejora para modelos locales (Ollama):** El sistema ya no intentará enviar por error claves secretas de pago (como `OPENAI_API_KEY`) a modelos que se ejecutan en Ollama (por ejemplo, modelos con nombres como `gpt-oss`). Además, ahora respeta correctamente la variable de configuración `OLLAMA_BASE_URL` para saber en qué dirección de red está el modelo local (por defecto `http://localhost:11434`).
- **Compatibilidad con OpenAI:** Se eliminó el parámetro `'n': 1` al hacer peticiones a OpenAI. La API ya devuelve una sola respuesta por defecto, y modelos más recientes (en el código se menciona `gpt-6-luna`) fallaban y daban error si recibían este parámetro de forma explícita.

## Cosas útiles
- **Soporte para Ollama (IA 100% gratis):** Permite procesar textos y extraer datos estructurados conectándose a modelos que corren en tu propia computadora de forma gratuita a través de Ollama.
- **Configuración sencilla por entorno:** Puedes definir la variable `OLLAMA_BASE_URL` en tu sistema para apuntar a cualquier servidor local donde tengas tus modelos.

## Avisos
- **Requisitos:** Requiere tener Python instalado y, si se usa de forma local y gratuita, tener instalado el programa Ollama con modelos descargados.
- **Límites en Ollama:** Si utilizas un intermediario (proxy) para Ollama que requiera clave de seguridad, deberás indicar el parámetro `api_key` explícitamente en el código, ya que por defecto ignorará las claves de entorno para evitar confusiones.
- **Costos:** El uso con Ollama es gratis. Si decides conectarlo a OpenAI o Vertex AI, se aplican las tarifas de pago de cada proveedor.
- **Licencia:** No se muestra en este cambio específico, pero usualmente los proyectos abiertos de Google usan licencias libres como Apache 2.0 [sin confirmar].

## ¿Sirve para sus proyectos?
**Sí.** Es muy útil para automatizaciones y aplicaciones web porque permite extraer datos limpios a partir de textos usando modelos locales y gratuitos con Ollama, evitando costos de APIs comerciales. Además, los cambios recientes garantizan que tus claves de pago no se filtren a entornos locales y que no haya errores de compatibilidad al conectarse a modelos externos.
