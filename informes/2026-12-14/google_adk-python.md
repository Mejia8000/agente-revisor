# google/adk-python

_Se revisaron los cambios: 1 commits, 6 archivos._

EN UNA LÍNEA:
Permite precargar un historial de mensajes y eventos previos al realizar pruebas de evaluación con agentes de IA.

UTILIDAD:
Baja (es un cambio interno y muy específico para la herramienta de pruebas del framework).

## Qué es
Es el repositorio de **Google ADK para Python** (*Agent Development Kit*), un conjunto de herramientas de código abierto para programar, evaluar y desplegar agentes de inteligencia artificial (enfocado principalmente en el ecosistema de Google y Gemini).

## Qué cambió
- **Historial previo en pruebas:** Se añadió el campo `events` a la configuración de sesiones de prueba (`SessionInput`). Esto permite simular una conversación o interacción previa antes de que el agente empiece a ser evaluado.
- **Limpieza de metadatos:** Al precargar estos eventos, el sistema los marca como "restaurados" y elimina metadatos internos viejos para evitar conflictos de seguridad con llamadas a funciones (*tools*).
- **Compatibilidad con formatos antiguos:** Se actualizó el conversor de casos de prueba locales para que también reconozca este historial de eventos.
- **Pruebas automáticas:** Se agregaron pruebas internas para verificar que el historial se cargue correctamente y se respete cuando una sesión ya existe.

## Cosas útiles
- **Ejemplo para crear eventos de prueba:** En las pruebas unitarias se muestra cómo estructurar un evento con texto y llamadas a herramientas usando tipos de datos compatibles con la API de Gemini:
  ```python
  from google.adk.events.event import Event
  from google.genai import types

  event = Event(
      content=types.Content(
          role="user",
          parts=[types.Part.from_text(text="Texto de contexto")],
      ),
      author="user",
  )
  ```
- El código del proyecto es completamente abierto y accesible en Python.

## Avisos
- **Requisitos:** Requiere Python y las librerías del framework (`google-genai`, `pydantic`, entre otras).
- **Costos y límites:** Aunque la librería es gratuita, evaluar agentes contra modelos de Google (Gemini) consume cuota de API, la cual puede tener costos si se superan los límites gratuitos *(sin confirmar: dependerá de la clave de API o cuenta de Google Cloud que configure cada usuario)*.
- **Alcance limitado:** El cambio solo afecta al módulo de evaluación (`evaluation`), no altera la ejecución regular del agente en producción.

## ¿Sirve para sus proyectos?
**No.** 
Para proyectos personales, aplicaciones web y automatizaciones generales, este cambio no aporta conectores a APIs externas nuevas ni modelos propios gratuitos. Solo tendría utilidad si ya estás utilizando específicamente la suite de evaluación formal de **Google ADK** para medir el rendimiento de tus agentes simulando conversaciones pasadas.
