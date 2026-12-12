# google-gemini/gemini-cli

_Se revisaron los cambios: 4 commits, 14 archivos._

EN UNA LÍNEA: Correcciones de seguridad en la lectura de variables de entorno y solución a bloqueos en bucle dentro del asistente de terminal de Gemini.

UTILIDAD: Media

## Qué es
Es la herramienta oficial de línea de comandos (CLI) de código abierto de Google para interactuar y automatizar tareas con los modelos de IA de Gemini directamente desde la terminal.

## Qué cambió
* **Seguridad en variables de entorno (`.env`):** Ahora se valida estrictamente el formato del identificador de región de Google Cloud / Vertex AI (`GOOGLE_CLOUD_LOCATION`) para evitar inyecciones de direcciones web maliciosas. Además, se bloquea la lectura de configuraciones de red, proxys y credenciales desde archivos `.env` ubicados en proyectos o carpetas no marcadas como confiables.
* **Corrección de bucles infinitos:** Se solucionó un problema por el cual, si la respuesta del modelo fallaba inesperadamente (`InvalidStream`) o una regla interna ("hook") frenaba al agente, el sistema seguía insistiendo automáticamente enviando "Please continue." (Por favor continúa) en bucle.
* **Archivos de agentes enlazados (symlinks):** Ahora el sistema detecta y carga configuraciones de agentes creadas como enlaces simbólicos (accesos directos en sistemas Unix/Linux/Mac) a archivos Markdown, gestionando de forma limpia los enlaces rotos o repetidos.
* **Estabilidad en comandos en segundo plano:** Al lanzar procesos en segundo plano desde la terminal, el sistema ahora descarta textos informativos y solo extrae identificadores numéricos de proceso (PID), evitando fallos de tipo `NaN` (no es un número).

## Cosas útiles
* **Expresión regular para validar regiones:** Puedes reutilizar en tus propios proyectos la expresión regular que añadieron para validar nombres de regiones de Vertex AI (`/^[a-zA-Z0-9](?:[a-zA-Z0-9-]{0,61}[a-zA-Z0-9])?$/`).
* **Lógica de aislamiento de archivos `.env`:** El código del commit muestra cómo filtrar variables peligrosas (como URLs de proxys o rutas de credenciales) si cargas archivos de configuración provistos por terceros.
* *Nota:* Estos cambios son correcciones internas; no añaden modelos nuevos ni APIs gratuitas adicionales.

## Avisos
* **Licencia:** Apache-2.0 (código abierto, permite uso personal y comercial).
* **Costos:** Requiere una clave de API de Gemini (que cuenta con un nivel gratuito con límites de uso por minuto) o una cuenta de Google Cloud / Vertex AI (que puede generar cobros según tu consumo).
* **Riesgos:** La actualización corrige un riesgo de seguridad donde carpetas externas no confiables podían sobrescribir configuraciones de red mediante archivos `.env`. Se recomienda actualizar si ejecutas este CLI en repositorios descargados de internet.

## ¿Sirve para sus proyectos?
**Sí.** Es útil si buscas automatizar tareas por consola o conectar scripts con la API gratuita de Gemini. También te sirve como referencia de código limpio en TypeScript si estás creando apps web o conectores propios y necesitas saber cómo validar regiones de Google Cloud o aislar variables de entorno de forma segura. *(Sin confirmar: si tu enfoque es únicamente crear páginas web sin interacción con la terminal, este programa no te resultará indispensable).*
