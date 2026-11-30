# google/adk-python

_Se revisaron los cambios: 8 commits, 57 archivos._

EN UNA LÍNEA: Correcciones y mejoras en el kit de agentes de Google para limitar tareas en memoria, conservar firmas de razonamiento y ajustar el conteo de tokens.

UTILIDAD: Media

## Qué es
Es una librería de código abierto en Python creada por Google para construir, probar y publicar agentes de inteligencia artificial. Permite conectar herramientas, gestionar sesiones, memorias y conectar diferentes modelos de lenguaje.

## Qué cambió
- **Protección y límites en tareas entre agentes (A2A):** El almacenamiento temporal en memoria ahora tiene un límite máximo de 10.000 tareas, borra las tareas terminadas después de 1 hora y no permite que un usuario vea o modifique las tareas creadas por otro.
- **Soporte de razonamiento en modelos (LiteLLM / Claude):** Al usar respuestas en tiempo real (streaming) con modelos de Anthropic, ahora se conservan los bloques de pensamiento firmados aunque vengan con texto vacío, evitando que se pierda la firma de verificación.
- **Conteo correcto de tokens para resumen:** Se corrigió el cálculo de uso de tokens cuando hay respuestas con varios pasos seguidos (*multi-hop*), evitando que el sistema resuma o recorte el historial antes de tiempo por sumar tokens repetidos.
- **Nombres en archivos y artefactos:** Los servicios de almacenamiento de archivos (como Google Cloud Storage y sistemas de archivos genéricos) ahora conservan correctamente el nombre para mostrar (`display_name`) de los archivos guardados.
- **Evaluaciones:** Se evitó un error al imprimir tablas de resultados cuando un puntaje o umbral está vacío (`None`).
- **Limpieza de código:** Se modernizó la forma de declarar tipos en Python y se arreglaron pruebas internas.

## Cosas útiles
- **Conexión con modelos propios o locales:** A través del conector `LiteLlm` integrado, se pueden conectar modelos locales o externos sin depender exclusivamente de Google Cloud.
- **Ejemplo reutilizable de caché con límite:** El archivo `_bounded_task_store.py` incluye una lógica limpia usando `collections.OrderedDict` para limitar elementos en memoria a un tope máximo y descartar los más viejos o vencidos tras 1 hora.

## Avisos
- **Límites en memoria:** Si ejecutas el servidor de agentes sin configurar una base de datos externa, las tareas terminadas se borrarán solas a los 60 minutos y se perderán todas si reinicias la aplicación.
- **Requisitos de Python:** Requiere versiones modernas de Python (Python 3.10 o superior, debido al formato de tipos `X | None`).
- **Licencia y Costos:** Licencia gratuita Apache 2.0. El uso de la librería no cuesta, pero conectarse a modelos comerciales (como Anthropic o Vertex AI) sí puede generar costos según el proveedor utilizado. (Tener cuenta gratuita en Google AI Studio permitiría usar modelos Gemini sin coste dentro de sus límites gratuitos, sin confirmar si aplica a tu cuenta).

## ¿Sirve para sus proyectos?
Sí. Sirve para tus aplicaciones web y automatizaciones porque el paquete incluye utilidades directas para levantar servidores con FastAPI y coordinar agentes que ejecutan herramientas. Además, la compatibilidad con LiteLLM facilita conectar APIs gratuitas o modelos propios sin quedar atado a los servicios de pago de Google.
