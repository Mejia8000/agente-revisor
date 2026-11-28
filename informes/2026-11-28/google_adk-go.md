# google/adk-go

_Se leyeron 15,000 de 419,133 líneas de código. (límite de 15,000; súbalo en fuentes.json)_

EN UNA LÍNEA: ADK para Go es un kit de código abierto de Google para crear, evaluar y desplegar agentes de inteligencia artificial en el lenguaje Go.
UTILIDAD: alta

## Qué es
- Es un toolkit de código abierto escrito en Go, desarrollado por Google.
- Sirve para construir, evaluar y desplegar agentes de IA sofisticados.
- Está optimizado para Gemini, pero funciona con otros modelos (es modelo-agnóstico).
- Se puede usar para sistemas con varios agentes, herramientas y despliegue en entornos como Google Cloud Run.
- Licencia: Apache 2.0 (salvo la carpeta internal/httprr, que tiene su propia licencia).
- Requiere Go 1.26.10 o posterior.
- Se instala con: `go get google.golang.org/adk/v2`.

## Qué hay nuevo
- Cambios importantes en la versión 2.0:
  - `session.NewEvent` ahora exige un `context.Context` como primer parámetro.
  - Se unieron `ToolContext` y `CallbackContext` en una sola interfaz `Context`.
  - Se eliminó la función antigua `NewEventWithContext`.
  - Se agregó `agent.StrictContextMock` para crear pruebas (mocks) que fallen en alto si se llama a un método no implementado.
  - Los mocks de contexto antiguos necesitan agregar funciones nuevas o embeddear `agent.StrictContextMock`.
- Nuevos paquetes y funciones:
  - `agentregistry`: cliente para el Registro de Agentes de Google Cloud (agentes A2A, servidores MCP, endpoints de modelos).
  - `auth`: proveedores de credenciales (API key, bearer token, OAuth2, credenciales predeterminadas de Google, cuentas de servicio).
  - `telemetry`: telemetría con OpenTelemetry, con opción de exportar a Google Cloud.
  - `model`: registro para crear modelos por nombre.
  - `plugin`: hooks para observar y interceptar la ejecución de agentes.
  - `workflow`: nodos de flujo de trabajo, reintentos y timeouts.
  - `platform`: proveedores para tiempo y UUIDs personalizables.

## Cosas útiles
- Servicios en memoria gratis para pruebas y desarrollo:
  - `session.InMemoryService()`
  - `artifact.InMemoryService()`
  - `memory.InMemoryService()`
- `runner.NewInMemory()` crea un corredor de agentes con todo en memoria, útil para desarrollo local y pruebas.
- Ejemplo de código para crear un agente (basado en `agent/agent.go`):
  ```go
  agente, err := agent.New(agent.Config{
      Name: "mi-agente",
      Description: "Responde preguntas",
      Run: func(ctx agent.InvokeContext) iter.Seq2[*session.Event, error] { ... },
  })
  ```
- Ejemplo de mock de contexto para pruebas (basado en README-v2.md):
  ```go
  type fakeContext struct {
      agent.StrictContextMock
  }
  ```
- Conectores listos para usar:
  - Agentes remotos A2A mediante `agentregistry.Client.RemoteAgent`.
  - Servidores MCP mediante `agentregistry.Client.MCPToolset`.
- Documentación para asistentes de código de IA: `adk.dev/llms.txt` y `adk.dev/llms-full.txt`.
- Ejemplos de código en la carpeta `examples` del repositorio.

## Avisos
- Requisito técnico: Go 1.26.10 o posterior.
- Licencia: Apache 2.0, excepto `internal/httprr` que tiene licencia distinta.
- El paquete `exp` contiene funciones no estables; pueden cambiar o eliminarse sin aviso.
- Algunos métodos de los mocks y envoltorios de contexto hacen `panic` si se llaman en situaciones no soportadas (por ejemplo, usar un contexto de callback como contexto de herramienta).
- La autenticación al Registro de Agentes usa credenciales predeterminadas de Google Cloud (ADC); el uso de servicios de Google Cloud puede generar costos (sin confirmar).
- Algunos archivos tienen derechos de autor de 2025 y 2026 (Google LLC).
- No se mencionan precios del kit en sí; es de código abierto y gratis para usar.

## ¿Sirve para sus proyectos?
Sí.
- Es de código abierto y gratis (licencia Apache 2.0), adecuado para proyectos personales.
- Permite conectores a APIs (A2A, MCP) y usar modelos propios o de otros proveedores, ya que es modelo-agnóstico.
- Sirve para apps web y automatizaciones, porque permite crear agentes, flujos de trabajo y desplegar en contenedores.
- Requiere saber programar en Go y tener instalada la versión 1.26.10 o posterior.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
