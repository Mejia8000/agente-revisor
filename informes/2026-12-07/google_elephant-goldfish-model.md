# google/elephant-goldfish-model

_Se revisaron los cambios: 2 commits, 6 archivos._

EN UNA LÍNEA: Herramienta de agentes para documentar y revisar software que ahora reporta con exactitud si un agente no logró leer parte del código.

UTILIDAD: Baja

## Qué es
Es un complemento (plugin) de código abierto para agentes de inteligencia artificial. Su función es ayudar a redactar especificaciones, revisar diseños de software y generar documentación automática del código analizando repositorios.

## Qué cambió
* **Reporte de fallos del explorador:** Antes, si el agente explorador (`goldfish-explorer`) fallaba o superaba el límite de tamaño, dejaba un texto genérico de error. Ahora divide los archivos en bloques de unas 1.500 líneas y registra exactamente qué líneas leyó (`files_read`). Si falla o no lee todo, reintenta una vez; si vuelve a fallar, marca visiblemente las líneas exactas que faltaron y genera un aviso con el comando necesario para volver a ejecutarlo.
* **Ejemplo real en la documentación:** Se agregó al archivo `README.md` un caso real donde el sistema detectó olvidos en un diseño (como olvidar compilar un servicio de Cloudflare Worker).
* **Pruebas automáticas:** Se añadieron pruebas y escenarios para asegurar que el sistema nunca oculte cuando una parte del código se quedó sin revisar.

## Cosas útiles
* **Ejemplos de prompts y esquemas estructurados:** En los archivos `SKILL.md` y `worker-return.schema.json` hay ejemplos reutilizables de cómo dar instrucciones a un agente en formato JSON para que audite código y reporte rangos exactos de líneas sin inventar datos.
* No incluye modelos de IA para descargar ni APIs gratuitas.

## Avisos
* **Licencia:** Código abierto (Apache-2.0, según se indica en las cabeceras de las pruebas).
* **Costos:** Aunque la herramienta es abierta, usar agentes que leen miles de líneas de código puede consumir una gran cantidad de llamadas (tokens) a modelos de IA (sin confirmar: el costo final dependerá del proveedor de IA que use el usuario).
* **Límites:** El propio proyecto aclara que estas revisiones con agentes no sustituyen las pruebas técnicas ni la revisión de código hecha por personas.
* **Requisitos:** Está pensado para integrarse dentro de entornos de agentes de programación compatibles (sin confirmar el listado exacto de plataformas compatibles).

## ¿Sirve para sus proyectos?
**No.** 
No está pensado para conectar APIs gratuitas, no contiene modelos propios listos para usar ni aporta componentes directos para crear aplicaciones web o automatizaciones generales. Es una herramienta especializada en auditoría y diseño técnico para proyectos de software muy grandes o complejos.
