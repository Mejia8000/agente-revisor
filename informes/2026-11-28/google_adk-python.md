# google/adk-python

_Se revisaron los cambios: 1 commits, 2 archivos._

EN UNA LÍNEA: Corrección para evitar que se corte por error la conexión con el filtro de seguridad (Model Armor) cuando varios agentes funcionan a la vez.

UTILIDAD: baja

## Qué es
Es el repositorio del kit de herramientas de Google para Python (ADK - Agent Development Kit), diseñado para crear, probar y desplegar agentes de inteligencia artificial mediante código.

## Qué cambió
Se corrigió un error en el conector de **Model Armor** (una herramienta de Google Cloud que revisa que las entradas y salidas de la IA sean seguras). 
Antes, cuando un proceso de agente se cerraba, desconectaba el cliente de red por completo. Si había otros agentes usando esa misma conexión al mismo tiempo, fallaban. Con este cambio, el método `close()` ya no desconecta abruptamente al cliente compartido, dejándolo abierto mientras el ciclo de eventos siga activo.

## Cosas útiles
* **Ejemplo de arquitectura de agentes:** El archivo de pruebas (`test_model_armor_plugin.py`) muestra cómo estructurar pruebas y código usando `Agent`, `App`, `Runner` y `InMemorySessionService` dentro del ecosistema de Google ADK.
* No se incluyen modelos ni APIs gratuitas en este cambio.

## Avisos
* **Servicios de pago:** El plugin afectado se conecta con Google Cloud Model Armor, lo que requiere un proyecto configurado en Google Cloud y credenciales válidas; estos servicios en la nube suelen ser de pago tras superar límites de prueba (costos específicos: sin confirmar).
* **Entorno técnico:** El código utiliza programación asíncrona avanzada de Python (`asyncio`).

## ¿Sirve para sus proyectos?
No. Este cambio es solo un arreglo interno para una herramienta específica de seguridad empresarial de Google Cloud (Model Armor). Si estás haciendo proyectos personales con modelos propios o APIs gratuitas, esta modificación puntual no te aporta valor ni funcionalidades nuevas.
