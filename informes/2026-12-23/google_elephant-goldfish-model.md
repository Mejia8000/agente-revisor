# google/elephant-goldfish-model

_Se revisaron los cambios: 7 commits, 49 archivos._

EN UNA LÍNEA: EGM integra soporte nativo para OpenSpec en todas sus habilidades de diseño, revisión y detección de desviaciones, manteniendo el formato Markdown clásico por defecto.

UTILIDAD: Media.

## Qué es
Es un complemento (plugin) de código abierto para entornos asistidos por IA (como Claude Code, Codex, Windsurf, entre otros) que permite planificar, redactar, revisar y auditar documentos de diseño de software mediante agentes que actúan como redactores o revisores aislados sin contexto previo.

## Qué cambió
- **Integración con OpenSpec:** Se conectaron las habilidades (`egm-brainstorm`, `egm-draft`, `egm-review`, `egm-review-loop`, `egm-resolve` y `egm-drift-report`) al módulo de formatos para soportar paquetes de cambio de OpenSpec (`openspec/changes/<slug>/` en modalidades `lite` y `full`) además del formato Markdown tradicional (`docs/designs/`).
- **Pruebas automáticas e integración continua:** Se añadieron plantillas de prueba (*fixtures*), pruebas de unidad e integración para la herramienta de consola de OpenSpec y un flujo de GitHub Actions (`openspec-fixtures.yml`) para verificar la compatibilidad en Linux y Windows.
- **Actualizaciones de documentación y reglas:** Se actualizaron guías de arquitectura, flujo de trabajo, preguntas frecuentes y reglas para herramientas como Windsurf/Devin Desktop.
- **Mantenimiento web:** Se actualizaron las dependencias `css-what` y `semver` en el sitio web de documentación.

## Cosas útiles
- **Código de pruebas y validación de CLI:** En `tests/unit/test_format_modules.py`, hay ejemplos de código en Python para invocar herramientas externas por línea de comandos sin colores, capturando JSON de forma segura y controlando versiones semánticas.
- **Plantillas de especificaciones:** En `tests/fixtures/openspec/`, se encuentran ejemplos mínimos de especificaciones y tareas (`proposal.md`, `design.md`, `tasks.md`, `spec.md`).

## Avisos
- **Requisitos adicionales para OpenSpec:** El uso del modo OpenSpec requiere Node.js (versión 20.19.0 o superior) y la herramienta `@fission-ai/openspec` (versión `>= 1.2.0, < 2.0.0`) instalada en el sistema.
- **Consumo de tokens / Costos de IA:** Ejecutar revisiones completas lanza múltiples subagentes en paralelo (de 6 a más de 10 llamadas independientes), lo cual consume una cantidad considerable de tokens de la API o proveedor utilizado.
- **Aislamiento de contexto:** Las revisiones requieren que el entorno anfitrión permita crear subagentes limpios (sin historial del hilo principal); si el entorno no lo soporta, el flujo de revisión se detiene.
- **Licencia:** El repositorio utiliza la licencia Apache 2.0.

## ¿Sirve para sus proyectos?
No (o muy poco). 
Aunque el proyecto es de código abierto y gratuito, no es una biblioteca de código para construir aplicaciones web ni un conector para automatizar APIs. Es una metodología y conjunto de instrucciones (prompts y habilidades) orientada a la ingeniería de software y diseño arquitectónico dentro de asistentes de código (harnesses). No aporta componentes reutilizables directos para sus proyectos personales de desarrollo web o conectores de IA gratuita.
