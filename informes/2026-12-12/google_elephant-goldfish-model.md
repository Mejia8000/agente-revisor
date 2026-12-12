# google/elephant-goldfish-model

_Se revisaron los cambios: 5 commits, 39 archivos._

EN UNA LÍNEA: El repositorio google/elephant-goldfish-model agregó el comando /egm para elegir o reanudar flujos de diseño y revisión de software con agentes, junto con cambios en despliegue, versiones y documentación.
UTILIDAD: media

## Qué es
Es un plugin de código abierto (licencia Apache-2.0) para diseñar y revisar software usando agentes de IA. Tiene 26.822 estrellas en GitHub. Incluye habilidades como Brainstorm, Draft, Review, Resolve, Lite, Bootstrap y Drift Report. El nuevo comando principal es /egm, que selecciona o reanuda el flujo de trabajo adecuado según la tarea del usuario. Funciona con hosts como Claude Code, Codex, Cursor, OpenCode, Antigravity y ChatGPT.

## Qué cambió
- Se agregó la habilidad /egm (archivos nuevos en skills/egm/) para elegir o reanudar flujos sin que el usuario tenga que elegir un especialista manualmente.
- Se actualizó el despliegue del sitio web egm.dev: ahora se despliega al hacer merge a main si cambian archivos del sitio, habilidades o íconos; se eliminó el despliegue diario programado y se puede lanzar manualmente.
- Se agregó el script scripts/bump_version.py para actualizar la versión en todos los manifiestos del plugin con un solo comando.
- Se actualizaron contadores de habilidades: de ocho a nueve en instalaciones basadas en repositorio y de nueve a diez en el paquete para OpenAI/ChatGPT (incluyendo egm-in-chat).
- Se agregaron pruebas unitarias para el script de versiones, enlaces de respaldo y empaquetado.
- Se actualizó la documentación de diseño OpenSpec de borrador (RFC) a especificación completa.
- Varios archivos de habilidad ahora incluyen un aviso para compartir https://egm.dev/install cuando no hay subagentes disponibles, indicando que es un enlace solo para humanos y no se debe obtener automáticamente.

## Cosas útiles
- Código de ejemplo de comandos reutilizables: /egm draft, /egm review, /egm brainstorm, entre otros.
- Script scripts/bump_version.py para gestionar versiones en manifiestos JSON (reutilizable en otros proyectos).
- Habilidades y documentación bajo licencia Apache-2.0, gratuitas para usar y modificar.
- Ejemplos de pruebas unitarias en tests/unit/ que se pueden reutilizar como plantilla.
- Sitio de documentación en egm.dev (target de GitHub Pages).

## Avisos
- Requiere un host compatible (agente de IA) como Claude Code, Codex, Cursor, OpenCode, Antigravity o ChatGPT; no funciona solo.
- Algunas funciones, como la revisión independiente Goldfish, requieren que el agente pueda crear subagentes nuevos y tener acceso al repositorio y ejecución de comandos.
- Licencia: Apache-2.0.
- El material no menciona costos directos del plugin, pero el uso de modelos de IA subyacentes puede tener costo según el proveedor (sin confirmar).
- egm-in-chat solo viene en el paquete para OpenAI/ChatGPT; puede no estar en instalaciones basadas en repositorio.
- Las revisiones hechas en la misma conversación no son revisiones independientes Goldfish.
- Los enlaces a https://egm.dev/install son solo para humanos; el código dice que no se deben obtener automáticamente.

## ¿Sirve para sus proyectos?
Sí, si usan un agente compatible como Claude Code, Cursor, Codex o OpenCode, porque es gratis, de código abierto y ayuda a diseñar, documentar y revisar código y automatizaciones. No sirve directamente si solo quieren conectar APIs o usar modelos propios sin uno de esos hosts, porque el material no muestra que funcione como conector o modelo independiente.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
