# google/elephant-goldfish-model

_Se revisaron los cambios: 2 commits, 3 archivos._

EN UNA LÍNEA: Un complemento (plugin) para asistentes de programación con IA que ayuda a diseñar y revisar código mediante agentes especializados.

UTILIDAD: Baja

## Qué es
Es una extensión de código abierto diseñada para asistentes de IA comerciales (como Claude Code, ChatGPT Work o Codex). Su función es guiar al usuario en la creación de especificaciones técnicas, lluvia de ideas sobre nuevas funciones y revisión de código existente frente a su documentación, usando subagentes independientes para evaluar cada parte.

## Qué cambió
En los últimos cambios se realizaron dos ajustes principales:
1. **Mejoras en la guía de inicio (README):** Se detalló con más claridad qué hacer según el caso (si ya tienes código o si empiezas desde cero). Se explicó que el sistema genera reportes intermedios (como `zoom_out_report.md` o reportes fechados de diferencias) y que espera confirmación del usuario en cada paso antes de continuar. También se aclaró que para revisar código se necesita una plataforma que permita crear subagentes.
2. **Propuesta para la plataforma Muse:** Se agregó un documento de diseño (`docs/designs/muse_routing.md`) que propone cómo hacer que el plugin reconozca automáticamente el entorno llamado "Muse" y cargue sus reglas de seguridad y carpetas de trabajo.

## Cosas útiles
- **Ideas de flujo de trabajo:** Muestra una estructura organizada y reutilizable para crear software con IA: primero una lluvia de ideas (`concepts_brief.md`), luego un borrador (`design_draft.md`) y finalmente revisiones por etapas que guardan reportes paso a paso.
- **Sin código listo para conectar:** No incluye modelos de IA gratuitos para descargar, ni conectores directos o APIs sin costo que puedas importar en tus proyectos.

## Avisos
- **Requisitos de entorno:** No funciona de forma independiente; necesita ejecutarse dentro de plataformas específicas de agentes (Claude Code, ChatGPT Work, Codex, Antigravity CLI o Muse).
- **Costos:** Estas plataformas y los modelos avanzados que ejecutan subagentes suelen requerir suscripciones de pago o saldo de API comercial (*sin confirmar si permiten conectarse a modelos locales gratuitos en todos los entornos soportados*).
- **Límites técnicos:** La propuesta menciona límites estrictos de tamaño para las instrucciones (menos de 24.000 bytes) y fallos reportados en ciertas versiones de plataformas como Muse al aislar subagentes (problema #519).

## ¿Sirve para sus proyectos?
**No.** 
Tus proyectos se centran en automatizaciones, aplicaciones web y herramientas con IA gratuita (modelos locales o APIs libres). Este repositorio no es una librería de código para integrar en tus programas, sino un conjunto de instrucciones y habilidades diseñadas exclusivamente para trabajar dentro de asistentes de programación cerrados y generalmente de pago. Lo único aprovechable sería leer sus documentos para copiar la lógica de cómo dividen el trabajo de diseño y revisión, pero la herramienta como tal no se ajusta a tus necesidades.
