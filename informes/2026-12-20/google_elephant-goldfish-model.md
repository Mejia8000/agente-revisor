# google/elephant-goldfish-model

_Se revisaron los cambios: 1 commits, 2 archivos._

EN UNA LÍNEA: El repositorio google/elephant-goldfish-model publicó un diseño para agregar un modo interactivo a su plugin de revisión de software con agentes.

UTILIDAD: media

## Qué es
Hechos del material:
- Es un plugin de código abierto para diseñar y revisar software usando agentes de IA.
- Tiene una herramienta llamada egm-resolve que ayuda a aplicar correcciones a partir de reportes de revisión.
- El cambio nuevo es un documento de diseño (borrador) para agregar un segundo modo llamado "Interactive Walkthrough" a egm-resolve.
- El modo actual se llama "Propose Resolutions" y crea parches de antemano.
- El nuevo modo recorre los problemas uno por uno (primero los graves "Blocker", luego los "Major") y guarda las decisiones en un archivo llamado resolve_decisions.md.
- Solo modifica el documento objetivo después de que el usuario confirme los cambios.
- Soporta varios reportes de revisión, detecta si se corta el alcance del proyecto y permite retomar una sesión anterior.
- No agrega un nuevo comando; todo se hace dentro del comando existente /egm-resolve.
- Según el material, el repositorio tiene 27.724 estrellas.

Suposiciones (sin confirmar):
- Que el diseño se implementará exactamente como se describe en el documento.
- Que usar el plugin no tiene costo (el código es open-source, pero puede necesitar modelos de IA de terceros que sí cobran).

## Qué cambió
Hechos del material:
- Se agregó el archivo docs/designs/egm_resolve_walkthrough.md con el diseño detallado del nuevo modo.
- Se modificó docs/designs/README.md para incluir el nuevo documento en la tabla de diseños.
- El cambio está vinculado al issue o pull request #678.
- El plan propone dividir el archivo principal de egm-resolve en archivos de referencia más pequeños para no superar un límite de 24.000 bytes.
- Se mencionan cambios en scripts de empaquetado, pruebas automáticas y guías de usuario.

Suposiciones (sin confirmar):
- Que el código real se escribirá en las dos fases descritas y que todas las pruebas pasarán.

## Cosas útiles
- Documento de diseño gratuito y de código abierto con el flujo paso a paso del modo interactivo.
- Ejemplo de estructura para el archivo de decisiones resolve_decisions.md.
- Plan de implementación con lista de pruebas y verificaciones.
- No se mencionan modelos, APIs ni herramientas gratis específicas en el material.

## Avisos
- Es un documento de diseño en estado "Draft" (borrador), no código final listo para instalar.
- Requiere un entorno compatible con el plugin (por ejemplo, Claude Code, Codex, Cursor u otros harnesses mencionados).
- Puede requerir acceso a modelos de IA externos que tengan costo, aunque el plugin sea open-source.
- El diseño menciona la licencia Apache-2.0, pero no se confirma que sea la licencia del repositorio completo.
- Límite técnico: el archivo principal de la habilidad no debe superar los 24.000 bytes.
- Riesgo de seguridad: la regla de solo lectura se aplica mediante instrucciones al modelo, no mediante un aislamiento técnico (sandbox).
- El archivo resolve_decisions.md no debe subirse a control de versiones por error.

## ¿Sirve para sus proyectos?
Sí, porque es de código abierto y puede integrarse con modelos propios o conectores a APIs en proyectos personales. Sin embargo, es solo un diseño en borrador y puede requerir modelos de IA de pago.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
