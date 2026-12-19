# google/adk-python

_Se revisaron los cambios: 1 commits, 2 archivos._

EN UNA LÍNEA: Herramienta oficial de Google en Python para programar, probar y desplegar agentes y flujos de trabajo con inteligencia artificial.

UTILIDAD: Alta.

## Qué es
Agent Development Kit (ADK) es una librería de código abierto en Python para crear sistemas de agentes de inteligencia artificial. Permite diseñar flujos de trabajo basados en gráficos (pasos estructurados, repeticiones, pausas para confirmación humana), conectar herramientas externas (funciones propias, especificaciones OpenAPI, protocolo MCP) y evaluar el rendimiento del agente. Aunque está adaptado para Gemini, el proyecto declara ser compatible con diferentes modelos de lenguaje.

## Qué cambió
En esta actualización solo hubo cambios y correcciones en la documentación (`README.md` y enlaces en `pyproject.toml`):
* Se agregaron instrucciones paso a paso para iniciar proyectos rápidamente con el comando `adk create mi_agente`.
* Se aclaró que para usar el sistema de pruebas se debe instalar con `pip install "google-adk[eval]"`.
* Se añadieron enlaces y menciones a funciones como agentes de voz y video en tiempo real, interacción entre agentes remotos (protocolo A2A) y opciones de despliegue con variables de entorno.
* Se cambiaron los enlaces de documentación hacia el nuevo dominio oficial (`adk.dev`).

## Cosas útiles
* **Comando de inicio rápido:** `adk create <nombre_proyecto>` genera la estructura básica, el archivo de configuración `.env` y el archivo de entrada para conectar tu clave de API de Gemini (disponible gratis en Google AI Studio).
* **Interfaz visual local:** Incluye un comando para abrir un entorno web local (`adk web`) y probar o depurar el agente visualmente.
* **Contexto para programar con IA:** Ofrecen los archivos `llms.txt` y `llms-full.txt` (en su web) para cargarlos en modelos de lenguaje si usas asistentes de código para programar.
* **Compatibilidad de herramientas:** Permite conectar herramientas personalizadas, llamadas a APIs tipo OpenAPI y herramientas bajo el estándar MCP.

## Avisos
* **Requisitos:** Necesita Python 3.11 o superior.
* **Licencia:** Apache 2.0 (código abierto comercialmente usable).
* **Costos:** La librería es gratuita y admite el uso de claves gratuitas de Google AI Studio, pero el uso intensivo de APIs externas o el despliegue en servicios de Google Cloud (Cloud Run, GKE) puede generar cobros en la nube.
* **Riesgos y límites:** La integración con modelos locales propios no se detalla a fondo en este cambio del README, por lo que requerirá verificar adaptadores específicos en su documentación (sin confirmar).

## ¿Sirve para sus proyectos?
**Sí.** Encaja directamente con proyectos de automatizaciones, aplicaciones web y conectores a APIs:
1. Permite crear agentes estructurados y conectarlos a APIs externas usando Python.
2. Funciona con las claves de Gemini de Google AI Studio (que ofrecen nivel gratuito).
3. Incluye soporte para flujos complejos (automatizaciones paso a paso con toma de decisiones) y herramientas de evaluación para medir si el agente responde correctamente antes de integrarlo en una app web.
