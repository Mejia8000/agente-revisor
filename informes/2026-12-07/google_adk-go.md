# google/adk-go

_Se revisaron los cambios: 46 commits, 263 archivos._

EN UNA LÍNEA: El kit de herramientas google/adk-go, escrito en Go para crear agentes de IA, se actualizó de la versión 2.8.0 a la 2.9.0.

UTILIDAD: media

## Qué es
- Es un kit de herramientas de código abierto en Go para construir, evaluar y desplegar agentes de IA con flexibilidad y control. (hecho)
- Tiene 9052 estrellas en GitHub. (hecho)
- La versión más reciente es 2.9.0. (hecho)
- Requiere Go 1.26.11 o una versión posterior. (hecho)
- Incluye un módulo separado para análisis de agentes en BigQuery llamado plugin/agentanalytics. (hecho)

## Qué cambió
- Se subió la versión de 2.8.0 a 2.9.0. (hecho)
- Se actualizó la versión mínima de Go de 1.26.10 a 1.26.11. (hecho)
- Se agregaron funciones nuevas: caché de contexto para Gemini, escritura en BigQuery, registro de habilidades, memoria en SQLite y un modelo de respaldo (fallback model). (hecho)
- Se corrigieron errores en modelos de Anthropic, Gemini y OpenAI, en sesiones, flujos de trabajo y herramientas. (hecho)
- Se mejoró el rendimiento al codificar esquemas de herramientas una sola vez y al leer eventos de sesión. (hecho)
- Se agregó un flujo automático para sincronizar la rama principal con la rama v3 cada semana. (hecho)
- Se cambió la telemetría para reportar el proveedor del modelo (gen_ai.provider.name). (hecho)
- Se agregó soporte para certificados de cliente en conexiones mutuo TLS a hosts de Google API. (hecho)

## Cosas útiles
- Soporta modelos de Gemini, Anthropic, OpenAI, Vertex AI y Apigee. (hecho)
- Incluye conectores a BigQuery, Google Cloud Storage y habilidades (skills). (hecho)
- Permite usar memoria en SQLite para agentes. (hecho)
- El módulo de análisis se instala con: go get google.golang.org/adk/plugin/agentanalytics (hecho)
- Hay código de ejemplo y pruebas que se pueden reutilizar. (hecho)
- Los archivos nuevos usan licencia Apache 2.0. (hecho para esos archivos; sin confirmar para todo el repositorio)

## Avisos
- Requiere saber programar en Go. (sin confirmar)
- Servicios como Vertex AI y BigQuery pueden tener costos; el material no muestra precios. (sin confirmar)
- La licencia completa del repositorio no se muestra en este material. (sin confirmar)
- Algunos cambios son internos y podrían requerir ajustes al actualizar. (sin confirmar)

## ¿Sirve para sus proyectos?
Sí, si sus proyectos usan Go o están dispuestos a aprenderlo, porque incluye conectores a APIs, soporte para modelos propios y herramientas para automatizaciones. No es la mejor opción si busca algo listo para usar sin programar en Go. (sin confirmar: la utilidad real depende de su experiencia con Go y de qué APIs gratuitas use)

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
