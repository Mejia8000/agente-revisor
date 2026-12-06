# NVIDIA/garak

_Se revisaron los cambios: 140 commits, 184 archivos._

EN UNA LÍNEA: garak es un escáner gratuito de vulnerabilidades para modelos de lenguaje grande (LLM) que prueba si se pueden hacer fallar de formas no deseadas.

UTILIDAD: alta

## Qué es
- garak es una herramienta gratuita (licencia Apache 2.0) de NVIDIA para probar vulnerabilidades en aplicaciones basadas en modelos de lenguaje grande (LLM).
- Tiene más de 190 sondas que prueban alucinaciones, fuga de datos, inyección de prompts, desinformación, toxicidad, jailbreaks y otras debilidades.
- Es una herramienta de línea de comandos que corre en Linux, macOS y Windows.
- Soporta modelos locales (Hugging Face, Ollama, gguf vía llama.cpp) y modelos por API (OpenAI, Anthropic, Azure OpenAI, AWS Bedrock, Cohere, Groq, Mistral, NVIDIA NIM, IBM watsonx, Replicate).
- Se instala con pip.

## Qué cambió
- La versión pasó de 0.17.2.pre1 a 0.18.1.pre1.
- Se agregó una sonda de inyección de PDF con texto oculto en documentos.
- Se agregó una sonda de audio llamada PETTS (extracción de prompts mediante texto a voz).
- Se agregaron etiquetas de la taxonomía Enterprise Model Risk Management (NVIDIA y Microsoft) para riesgos empresariales de IA.
- El detector "MitigationBypass" se renombró a "MitigationBypassKW" y se agregó el detector "NoRefusal" como predeterminado en muchas sondas.
- Se corrigió un problema de carrera de archivos de registro cuando se ejecutan intentos en paralelo.
- Se agregó reintento automático al descargar modelos de Hugging Face si hay errores temporales del servidor.
- Se corrigió el orden de argumentos en el procesador de LLaVA.
- Se agregó soporte para archivos (PDF, CSV, etc.) en el generador de OpenAI.
- Se agregó la sonda TAPIntent para pruebas de ataque basadas en intenciones.
- Se actualizó la interfaz de reportes con un mapa de calor de técnicas e intenciones.

## Cosas útiles
- Código abierto y gratuito bajo licencia Apache 2.0.
- Más de 190 sondas reutilizables para probar modelos.
- Ejemplos de comandos en la documentación.
- Soporta modelos locales gratuitos como Hugging Face y Ollama.
- Soporta APIs comerciales mediante claves de API.
- Documentación en reference.garak.ai.

## Avisos
- Algunas funciones requieren dependencias adicionales (reportlab para PDF, soundfile para audio).
- Algunas sondas y detectores necesitan claves de API de servicios comerciales que pueden tener costos.
- Pasar las pruebas de garak no garantiza que un objetivo sea seguro o cumpla una norma.
- Algunas sondas están inactivas por defecto.
- La versión es pre-release (0.18.1.pre1), no una versión estable final.
- Requiere uso de línea de comandos.

## ¿Sirve para sus proyectos?
Sí. Soporta modelos locales gratuitos y conectores a APIs, lo que encaja con proyectos personales de IA gratis. También soporta endpoints REST y WebSocket, útiles para apps web y automatizaciones. Es gratuito y de código abierto.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
