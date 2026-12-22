# google/adk-python

_Se revisaron los cambios: 17 commits, 64 archivos._

EN UNA LÍNEA: Google ADK Python es una herramienta gratuita de código abierto para crear, evaluar y desplegar agentes de inteligencia artificial en Python.

UTILIDAD: alta

## Qué es
Hechos:
- Es un kit de herramientas de código abierto escrito en Python.
- Sirve para construir, evaluar y desplegar agentes de IA con flexibilidad y control.
- El repositorio tiene 22 774 estrellas.
- Varios archivos nuevos incluyen el aviso de licencia Apache License 2.0 y derechos de autor de Google LLC.

Suposiciones:
- Es un proyecto de Google (sin confirmar, aunque los paquetes y derechos de autor lo indican).

## Qué cambió
Hechos:
- Se agregó el plugin `ToolOutputClippingPlugin` para recortar salidas muy grandes de herramientas antes de enviarlas al modelo, con opción de guardar la versión completa en un archivo (artefacto).
- Se cambió el comportamiento de los trabajadores paralelos: los reintentos se aplican a cada elemento y el trabajador completo ya no se reintenta si falla como un grupo.
- Las transferencias entre agentes ahora solo se permiten a agentes declarados; de lo contrario se lanza un error.
- En la evaluación, el modelo que califica (`judge_model`) puede ser una instancia ya configurada y no solo un nombre de texto.
- Cuando una evaluación repite un caso varias veces, cada repetición usa una sesión nueva y se copian los archivos de la sesión original.
- El conector de Claude ahora acepta encabezados, tiempo de espera y cuerpo extra desde la configuración HTTP.
- Se ignoran las partes de "pensamiento" del modelo al puntuar respuestas en la evaluación.
- Se agregó soporte para caracteres chinos, japoneses y coreanos (CJK Extension B) y selectores de variación Unicode en el tokenizador.
- Se corrigió el listado de resultados en Google Cloud Storage para no incluir carpetas ni archivos que no son resultados.

Suposiciones:
- Estos cambios ya están publicados para usar (sin confirmar).

## Cosas útiles
- Plugin `ToolOutputClippingPlugin` con código fuente incluido.
- Ejemplo de código para usar el plugin con `LlmAgent` y `App`.
- Soporte para herramientas integradas como `load_artifacts` y `load_mcp_resource`.
- Pruebas de ejemplo (`tests`) que muestran cómo usar agentes, evaluación y flujos.

Ejemplo de código reutilizable (del material):
```python
from google.adk.agents import LlmAgent
from google.adk.apps import App
from google.adk.plugins import ToolOutputClippingPlugin

agent = LlmAgent(name="ops_agent", tools=[...])

app = App(
    name="ops_app",
    root_agent=agent,
    plugins=[
        ToolOutputClippingPlugin(
            max_chars=20_000,
            strategy="head_tail",
            save_to_artifact=True,
        )
    ],
)
```

## Avisos
Hechos:
- Licencia: Apache License 2.0 (según los encabezados de los archivos nuevos).
- El repositorio es de código abierto, pero usar modelos de IA como Gemini o Claude puede tener costos según el proveedor.
- Se requiere Python.
- El plugin de recorte puede saltarse callbacks de nivel de agente después de recortar una salida.
- El guardado en artefactos tiene un límite predeterminado de 20 MB.
- Algunos cambios pueden afectar flujos existentes (transferencias más restrictivas, trabajadores paralelos sin reintento de lote completo).

Suposiciones:
- No hay costo por descargar o usar el repositorio en sí (sin confirmar, aunque es open-source).

## ¿Sirve para sus proyectos?
Sí. Es una herramienta gratuita de código abierto para crear agentes de IA en Python, conectar APIs y herramientas, usar modelos propios o externos, y crear automatizaciones y apps web. Incluye ejemplos de código y plugins listos para usar.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
