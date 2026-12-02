# google/elephant-goldfish-model

_Se revisaron los cambios: 8 commits, 17 archivos._

EN UNA LÍNEA: Google publicó la versión 0.2.0 de un plugin gratuito y de código abierto que ayuda a diseñar y revisar software usando agentes de IA.
UTILIDAD: media
## Qué es
[Hecho] Es un plugin de código abierto creado por Google para diseñar y revisar software con agentes de IA.
[Hecho] Tiene más de 24 000 estrellas en GitHub.
[Hecho] Los archivos de configuración muestran que la versión pasó de 0.1.1 a 0.2.0.
[Hecho] Incluye habilidades para lluvia de ideas, borrado de documentos, revisión independiente y otras tareas de ingeniería de software.
[Suposición - sin confirmar] Que la versión 0.2.0 ya está disponible para instalar públicamente.
## Qué cambió
[Hecho] Se actualizó la versión a 0.2.0 en varios archivos de plugin (plugin.json, .claude-plugin/plugin.json, .codex-plugin/plugin.json, .plugin/plugin.json).
[Hecho] Se agregaron dos diseños propuestos: "egm-in-chat" para usar el plugin en ChatGPT web y escritorio, y "egm_router" para crear un punto de entrada único con el comando /egm.
[Hecho] Se agregó una entrada de instalación reportada (no probada de forma independiente) para ZCode.
[Hecho] Se actualizaron dependencias del sitio web del proyecto (Astro, Starlight y otras librerías).
[Suposición - sin confirmar] Que los diseños propuestos se implementarán exactamente como se describen.
[Suposición - sin confirmar] Que ZCode funciona con este plugin.
## Cosas útiles
[Hecho] Es de código abierto y gratuito; el código está en el repositorio google/elephant-goldfish-model.
[Hecho] Incluye ejemplos de habilidades y agentes que se pueden revisar y reutilizar, como egm-lite, egm-brainstorm, egm-review y egm-resolve.
[Hecho] Tiene documentación de diseño y pruebas en la carpeta docs/designs y tests/unit.
[Hecho] Puede instalarse en varios entornos: Claude Code, Codex, Cursor, ChatGPT, omp y Muse, según la documentación del repositorio.
[Suposición - sin confirmar] Que los ejemplos de código se pueden copiar directamente en proyectos personales sin cambios mayores.
## Avisos
[Hecho] Es un plugin para hosts de agentes, no un modelo de IA ni una API independiente; se necesita un host compatible (como Claude, Codex o Cursor) para usarlo.
[Hecho] Algunas funciones, como la revisión independiente con contexto nuevo, dependen de herramientas que no están disponibles en todos los chats o hosts.
[Hecho] El diseño de egm-in-chat está marcado como "propuesto" y pendiente de aprobación; no es una función final confirmada.
[Hecho] La evaluación de egm-in-chat es de un prototipo y no fue verificada de forma independiente.
[Hecho] La instalación en ZCode solo está reportada, no probada por los mantenedores.
[Hecho] El plugin no guarda documentos ni ofrece servicio alojado; depende de las reglas de privacidad y retención de cada host.
[Suposición - sin confirmar] Que no hay costos ocultos más allá de los que cobre el host de IA (por ejemplo, ChatGPT Plus o Work).
## ¿Sirve para sus proyectos?
Sí. Es gratuito y de código abierto, puede ayudar a revisar documentos y diseños en proyectos personales, y sus habilidades pueden reutilizarse en automatizaciones con IA. Sin embargo, no es un conector de API listo para usar ni un modelo propio; requiere instalarlo en un host compatible y configurarlo, por lo que no es una solución inmediata sin configuración.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
