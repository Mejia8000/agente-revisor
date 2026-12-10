# google/elephant-goldfish-model

_Se revisaron los cambios: 12 commits, 21 archivos._

EN UNA LÍNEA: Plugin de código abierto para que agentes de inteligencia artificial diseñen y revisen especificaciones y código de software.

UTILIDAD: Baja

## Qué es
Es un conjunto de instrucciones y herramientas (plugin) desarrollado por Google para agentes de programación (como Claude Code, Codex CLI o ChatGPT de escritorio). Su objetivo es estructurar cómo los agentes redactan documentos de diseño técnico y cómo varios subagentes colaboran para auditar el código o las especificaciones.

## Qué cambió
En las últimas actualizaciones se hicieron mejoras de mantenimiento, compatibilidad y documentación:
- **Corrección de rutas en revisiones:** En `.github/scripts/review_pr.py` se corrigió una regla para evitar que se elimine por error el punto inicial en carpetas ocultas (por ejemplo, convertía erróneamente `.github/` en `github/`).
- **Soporte para Windows:** Se adaptaron scripts de herramientas del sitio web y pruebas de integración para que funcionen con rutas nativas de Windows (`fileURLToPath`).
- **Validación de versiones:** El script de lanzamientos (`prepare_release.py`) ahora comprueba obligatoriamente que los archivos de configuración (`plugin.json`) sean objetos válidos y rechaza valores nulos o listas.
- **Clarificación de límites del proyecto:** Se documentaron decisiones de diseño donde se descartó (por ahora) que el plugin controle directamente navegadores web o haga diagnósticos automáticos de fallos sin soporte del agente anfitrión.
- **Trazas de comandos:** En las pruebas con Codex, ahora se detecta la lectura de archivos múltiples cuando se usan llaves en la consola (por ejemplo, `cat {archivo1,archivo2}`).
- **Documentación centralizada:** Se unificaron las instrucciones de instalación en `docs/harnesses.md` y se agregaron pruebas automáticas para asegurar que las guías del README y la página web no tengan comandos contradictorios.

## Cosas útiles
- **Código reutilizable en Python:** En `tests/integration/test_codex.py` hay una función sencilla (`expand_braces`) para expandir comandos de consola que agrupan archivos entre llaves `{a,b}`.
- **Ejemplo de pruebas de documentación:** El archivo `tests/unit/test_install_docs.py` muestra cómo comprobar mediante pruebas automatizadas que los comandos mostrados en la documentación web coincidan exactamente con la guía principal.

## Avisos
- **Requisitos:** Requiere trabajar dentro de aplicaciones compatibles de agentes de programación (Claude Code, ChatGPT Desktop, Codex CLI, Antigravity). En Windows, ejecutar sus pruebas completas requiere Git Bash y activar el "Modo de desarrollador" para crear enlaces simbólicos.
- **Dependencia de subagentes:** El flujo de revisión exige que el sistema permita crear agentes secundarios. Si la herramienta anfitriona no lo soporta, el proceso se detiene.
- **Costos:** Aunque este repositorio es de código abierto (licencia Apache 2.0), usarlo depende de las cuentas o suscripciones de las plataformas de IA anfitrionas (costos de estas plataformas sin confirmar según el plan que tengas).

## ¿Sirve para sus proyectos?
No.
Por qué: No es una librería o conector para enlazar modelos propios ni APIs gratuitas en tus aplicaciones web o automatizaciones. Es una extensión especializada en auditoría de software que solo funciona montada sobre agentes de programación específicos de escritorio o consola.
