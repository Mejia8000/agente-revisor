# google/elephant-goldfish-model

_Se revisaron los cambios: 1 commits, 12 archivos._

EN UNA LÍNEA: Se actualizaron las instrucciones de los agentes para permitir la revisión de varios archivos a la vez sin alterar sintaxis técnica ni reportar archivos de solo lectura.

UTILIDAD: Baja

## Qué es
Es un conjunto de instrucciones (prompts) y configuraciones para coordinar varios agentes de inteligencia artificial que revisan y diseñan documentos de software. Funciona con un modelo de agentes especializados ("Goldfish") que auditan diferentes aspectos técnicos y un coordinador ("Synthesizer") que junta los resultados en un reporte final.

## Qué cambió
- **Soporte para múltiples archivos:** Los agentes ahora pueden recibir una lista de archivos a revisar (`ActiveScopeFiles`) junto con archivos de contexto de solo lectura (`ReadOnlyContextFiles`), garantizando que no reporten errores sobre archivos que son solo de referencia.
- **Formato de citas unificado:** Los agentes ahora deben indicar los hallazgos con un formato estándar: `<ruta-relativa> (lines X-Y, <sección>)`.
- **Protección de sintaxis técnica (*Structured-Syntax Guard*):** En el agente de estilo (`agents/style.md`) se agregaron reglas explícitas para que no intente corregir ni reescribir palabras clave técnicas estándar (como `REQ-0001`, `GIVEN/WHEN/THEN`, casillas de verificación `- [ ]`, palabras normativas como `MUST` o `SHOULD`, etc.).
- **Control de carpeta de trabajo (*ScratchDir*):** El agente coordinador ahora valida la carpeta donde guardará los reportes antes de llamar a otros agentes; si la ruta no está permitida, se detiene de inmediato sin escribir nada.
- **Pruebas automáticas:** Se añadieron pruebas en Python (`test_format_modules.py`) para comprobar que los prompts no rompan estas nuevas reglas.

## Cosas útiles
- **Técnicas de *prompting* para agentes:** Los archivos dentro de `agents/` (como `style.md` o `synthesizer.md`) tienen ejemplos bien estructurados en texto sobre cómo indicarle a un modelo que ignore archivos de solo lectura o que respete sintaxis técnica sin deformarla. Se pueden copiar estas ideas de redacción para proyectos propios.
- *Nota:* No incluye modelos de IA para descargar ni conectores a APIs gratuitas.

## Avisos
- **Costos en tokens:** La arquitectura propone lanzar hasta 7 o más agentes en paralelo (incluso duplicados A/B para comparar resultados), lo que puede consumir muchos tokens rápidamente.
- **Entorno específico:** El material hace referencia a un adaptador para Claude Code (`.claude-plugin/agents/synthesizer.md`), por lo que su uso directo parece pensado para esa herramienta (*sin confirmar* si se adapta fácilmente a otras sin cambios).
- **Rendimiento con modelos pequeños:** Estas instrucciones son largas y complejas; podrían no funcionar bien en modelos de lenguaje pequeños o locales (*sin confirmar*).
- **Licencia:** El fragmento no especifica el tipo de licencia abierta (*sin confirmar*).

## ¿Sirve para sus proyectos?
No.
Por qué: No contiene modelos propios para descargar, conectores listos para APIs gratuitas, ni código de soporte para aplicaciones web o automatizaciones generales. Son principalmente archivos Markdown con instrucciones para un flujo de trabajo muy específico de revisión de documentos mediante agentes. Solo te serviría como lectura de referencia si necesitas diseñar prompts para un sistema de revisión de textos técnicos.
