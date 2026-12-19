# google/adk-python

_Se revisaron los cambios: 17 commits, 44 archivos._

EN UNA LÍNEA: Google actualizó su kit de herramientas ADK para Python con correcciones de errores y nuevas funciones para pausar sandboxes, compartir clientes de red y manejar el estado de agentes de IA.

UTILIDAD: alta

## Qué es
Hechos:
- Es un kit de herramientas de código abierto en Python para crear, evaluar y desplegar agentes de IA.
- El repositorio tiene 22.723 estrellas.
- Permite conectar agentes a APIs externas, manejar memoria y estado de sesiones, y ejecutar herramientas.
- Incluye soporte para Agent Engine y sandboxes de Google Cloud.

## Qué cambió
Hechos:
- Se agregó `idle_pause_seconds` para pausar un sandbox automáticamente tras un tiempo sin uso, y un método `pause()` para pausar sin cerrar el entorno.
- Los agentes remotos A2A ahora comparten la tarjeta del agente y el cliente HTTP entre sus copias.
- Se corrigió el orden de escritura del estado cuando varias herramientas actúan en paralelo.
- Se bloqueó el uso de módulos como pydantic, fastapi, la biblioteca estándar de Python y módulos privados en configuraciones de agentes.
- Las lecturas de sesiones en SQLite ahora usan una transacción de lectura para ver datos consistentes.
- Se permite enviar PDFs desde URLs HTTP a modelos de OpenAI como archivos.
- El reintentado de modelos ignora fragmentos parciales de streaming para no contar un error dos veces.
- Al deshacer cambios (rewind) se conservan los metadatos personalizados de los artefactos.
- La telemetría en SQLite ahora guarda los enlaces entre spans.

Suposiciones (sin confirmar):
- Que estos cambios ya están publicados y listos para instalar.
- Que la pausa automática del sandbox funciona en servidores con varios procesos (la documentación dice que solo es para un proceso o sesiones pegajosas).

## Cosas útiles
- Ejemplo de código para pausar y reanudar sandboxes (`pause()` y `idle_pause_seconds`).
- Ejemplo de cómo configurar agentes remotos A2A y compartir clientes HTTP.
- Ejemplo de pruebas para agentes, plugins y sesiones.
- Soporte para conectar con BigQuery, Dataplex y otros servicios de Google Cloud.
- Plugin para reintentar llamadas a modelos de lenguaje cuando fallan (`ReflectAndRetryModelPlugin`).

Suposiciones (sin confirmar):
- Que estos ejemplos se pueden copiar y usar directamente en otros proyectos.

## Avisos
- Requiere Python.
- Algunas funciones (Agent Engine, sandboxes gestionados) dependen de Google Cloud y pueden tener costos; el material no confirma que sean gratis.
- La licencia es Apache 2.0.
- La pausa automática del sandbox solo se recomienda en un solo proceso o sesiones pegajosas.
- El bloqueo de módulos puede impedir usar pydantic o fastapi dentro de la configuración de agentes.
- Las bases de datos SQLite de sesiones y telemetría se actualizan solas, pero los datos antiguos pueden no tener todos los campos nuevos.

## ¿Sirve para sus proyectos?
Sí. Sirve para proyectos personales con IA gratis, conectores a APIs, modelos propios, apps web y automatizaciones porque es de código abierto, permite conectar APIs externas y manejar estado. Sin embargo, si se usan funciones de Google Cloud puede haber costos y se necesita una cuenta de Google Cloud.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
