# google/elephant-goldfish-model

_Se revisaron los cambios: 1 commits, 12 archivos._

EN UNA LÍNEA: Google reemplazó las plantillas de reportes de su plugin de software por formularios estructurados y agregó pruebas para validarlos.

UTILIDAD: baja

## Qué es
Es un plugin de código abierto de Google para diseñar y revisar software con agentes. Tiene 26 496 estrellas en GitHub. (Hecho)

## Qué cambió
- Se eliminaron tres plantillas de issues en Markdown (.md): reporte de errores, propuesta de funcionalidad y tarea.
- Se agregaron tres formularios en YAML (.yml) con los mismos nombres y campos obligatorios.
- Se actualizaron archivos de documentación y reglas de contribución para enlazar los nuevos formularios .yml.
- Se agregó un archivo de prueba automática (test_issue_forms.py) que verifica que los formularios existan, tengan los campos requeridos y que los documentos no enlacen plantillas inexistentes.
- Los archivos muestran licencia Apache 2.0 y copyright de Google LLC de 2026. (Hecho)

## Cosas útiles
- Un script de prueba en Python que valida formularios de issues de GitHub. Se puede reutilizar para revisar que los formularios YAML de un proyecto tengan los campos necesarios. (Hecho)
- No se muestran modelos de IA, APIs gratis ni ejemplos de código para conectores o automatizaciones. (Hecho)

## Avisos
- Licencia: Apache 2.0. Se puede usar gratis, pero se debe respetar la licencia y no hay garantías. (Hecho)
- El material solo muestra cambios en formularios y documentación; no explica cómo instalar ni usar el plugin. (Hecho)
- No se confirma que el plugin funcione con modelos de IA propios ni con conectores a APIs externas. (sin confirmar)
- No se confirma si hay costos ocultos de infraestructura al usar el plugin. (sin confirmar)

## ¿Sirve para sus proyectos?
No. Sus proyectos son de IA gratis, conectores a APIs, modelos propios, apps web y automatizaciones. Este repositorio solo muestra cómo organizar reportes de errores y sugerencias en un proyecto de software; no entrega modelos, APIs ni código listo para usar en esos fines. (Hecho)

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
