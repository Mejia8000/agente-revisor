# google/elephant-goldfish-model

_Se revisaron los cambios: 7 commits, 32 archivos._

EN UNA LÍNEA: El repositorio google/elephant-goldfish-model es un complemento gratuito de código abierto para diseñar y revisar software con agentes de IA, que ahora suma soporte para ChatGPT web y escritorio.

UTILIDAD: media

## Qué es
Hechos:
- Es un plugin de código abierto bajo licencia Apache-2.0.
- Dice ser de Google, pero aclara que no es un producto oficialmente soportado por Google.
- Incluye habilidades para generar ideas (egm-brainstorm), redactar diseños (egm-draft), revisar documentos (egm-review) y tareas pequeñas (egm-lite).
- La nueva habilidad egm-in-chat permite revisar documentos y planificar en ChatGPT web y escritorio sin usar terminal ni repositorio.
- Las revisiones completas usan revisores independientes ("Goldfish") que empiezan sin la conversación anterior.
- Funciona como complemento en hosts como ChatGPT, Claude Code, Codex y Antigravity.

Suposiciones (sin confirmar):
- Que Google lo mantiene con actualizaciones constantes.
- Que todas las habilidades funcionan igual en cualquier host.

## Qué cambió
Hechos:
- Se quitó el requisito de ejecutor local ("requires_local_executor") para OpenAI y Codex.
- Se agregó la habilidad egm-in-chat y sus archivos de prueba, ícono y configuración para OpenAI.
- Se documentó el costo y tiempo de las revisiones en docs/faq.md con dos ejemplos de runs medidos (sin indicar costo en dinero).
- Se agregó la propuesta docs/designs/opencode_v2_guard.md para soportar OpenCode V2 con un plugin de seguridad ("guard") que aísla revisores.
- Se agregó el borrador docs/designs/openspec.md para integrar OpenSpec en el diseño de documentos.
- Se actualizó docs/harnesses.md para Antigravity CLI: los subagentes del plugin corren de solo lectura y se deben enviar directamente desde el agente raíz.
- Se actualizó scripts/pack_plugin.py para rechazar campos del manifiesto que no sean objetos JSON y para empaquetar la nueva habilidad de OpenAI.
- Se agregaron pruebas unitarias para empaquetado, ChatGPT, arneses y costos de revisión.

Suposiciones (sin confirmar):
- Que el plugin de OpenCode V2 funcionará en versiones futuras de OpenCode (el material advierte que versiones anteriores rompieron candidatos previos).
- Que la integración con OpenSpec se aceptará y se usará en la versión final.

## Cosas útiles
- Código para empaquetar el complemento: scripts/pack_plugin.py.
- Ejemplo de skill para revisar documentos en chat sin terminal: openai/skills/egm-in-chat/SKILL.md.
- Pruebas que se pueden reutilizar: tests/unit/test_chatgpt.py, tests/unit/test_packaging.py, tests/unit/test_review_cost_docs.py.
- Habilidad ligera para automatizaciones pequeñas: egm-lite.
- Documentación con ejemplos de tiempo y cantidad de revisores: docs/faq.md (una revisión completa de cinco etapas usa al menos 10 revisores).
- Licencia gratuita: Apache-2.0.

Nota: el material no menciona modelos de IA gratis ni APIs externas gratuitas específicas; depende del modelo que tenga cada host (por ejemplo, ChatGPT o Claude Code).

## Avisos
Hechos:
- No es un producto oficialmente soportado por Google.
- Las revisiones completas requieren subagentes de contexto fresco verificados, acceso a artefactos y, para repositorios, acceso al repositorio y ejecución de comandos.
- Hay que revisar las capacidades del chat antes de iniciar cada flujo completo.
- egm-in-chat hace revisión del mismo contexto, no revisión independiente ni Goldfish.
- Una revisión completa puede alcanzar el límite de uso de un plan de suscripción; el material no da un costo en dinero.
- OpenCode V2 y OpenSpec son propuestas o borradores, no funciones confirmadas.
- El guard de OpenCode V2 solo está probado en Linux arm64 con ciertas versiones; Windows no está verificado.
- El empaquetador no permite sobrescribir carpetas ni archivos ZIP existentes y rechaza rutas inseguras.

Suposiciones (sin confirmar):
- Que funcionará en planes gratuitos de ChatGPT sin límites adicionales.
- Que se pueden integrar conectores a APIs propios o modelos propios sin cambios mayores.

## ¿Sirve para sus proyectos?
No. El material no describe conectores a APIs propios ni soporte para modelos propios; es un complemento para hosts como ChatGPT, Claude Code o Antigravity, y varias funciones avanzadas están sin confirmar. Solo sirve si ya usan uno de esos hosts y están dispuestos a verificar capacidades antes de cada uso.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
