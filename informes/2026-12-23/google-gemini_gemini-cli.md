# google-gemini/gemini-cli

_Se revisaron los cambios: 1 commits, 5 archivos._

EN UNA LÍNEA: El repositorio google-gemini/gemini-cli endureció sus pruebas automáticas de GitHub para validar mejor el código que llega de forks externos.
UTILIDAD: baja

## Qué es
Hechos:
- Es un agente de inteligencia artificial de código abierto que funciona en la terminal y usa Gemini de Google.
- Tiene 110195 estrellas en GitHub.
- El cambio reciente solo afecta a los archivos de pruebas automáticas (CI/CD) y agrega una librería para leer archivos YAML.

Suposiciones (sin confirmar):
- Ninguna.

## Qué cambió
Hechos:
- Se modificaron dos flujos de trabajo de GitHub Actions: chained_e2e.yml y trigger_e2e.yml.
- Se agregó la librería js-yaml versión 4.3.2 a package.json y package-lock.json.
- Se agregó un archivo de pruebas (scripts/tests/chained-e2e-workflow.test.js) que revisa que los flujos cumplan reglas de seguridad.
- Los flujos ahora validan más estrictamente el nombre del repositorio, el código SHA y si el código viene de un fork externo (copia externa del proyecto).
- Se agregó un trabajo llamado "fork_approval" que requiere un ambiente llamado "eval-gate" antes de ejecutar pruebas en forks externos.
- Se redujeron los permisos: ya no usa "write-all" ni "read-all"; solo lectura de contenidos y escritura de estados en trabajos específicos.
- Se eliminó el uso de "always()" en varias condiciones para evitar ejecutar pasos tras fallos o cancelaciones.
- Se validan los archivos subidos como artefactos (tamaño máximo de 256 bytes y formato correcto).
- Se quitó el caché de npm en el trabajo de Windows.
- Las pruebas verifican que no haya interpolación insegura de variables en los scripts.

Suposiciones (sin confirmar):
- Que el ambiente "eval-gate" está configurado y funciona en este repositorio.
- Que js-yaml se usará para procesar archivos de configuración en las pruebas o en el agente.
- Que estos cambios eliminan por completo los riesgos de seguridad en las pruebas automáticas.

## Cosas útiles
Hechos:
- El archivo scripts/tests/chained-e2e-workflow.test.js es un ejemplo de código reutilizable para validar flujos de trabajo de GitHub Actions con Node.js y vitest.
- Incluye scripts en bash que revisan que un repositorio tenga formato "usuario/repo" y que un SHA tenga 40 caracteres hexadecimales.
- Incluye un ejemplo de lectura de archivos con límite de tamaño (256 bytes).

Suposiciones (sin confirmar):
- Que este código de prueba se puede copiar a otros proyectos sin cambios.

## Avisos
Hechos:
- Requiere una cuenta de GitHub y permisos para editar flujos de trabajo de GitHub Actions.
- El ambiente "eval-gate" debe existir para que los forks externos pasen la aprobación.
- El material no muestra para qué se usa exactamente la librería js-yaml versión 4.3.2.
- Los cambios son de infraestructura de pruebas, no del agente de IA en sí.

Suposiciones (sin confirmar):
- Que no hay costos adicionales por usar estos flujos más allá de los minutos de GitHub Actions.
- Que la licencia del repositorio es Apache-2.0 (solo se ve ese identificador en el archivo de prueba agregado).

## ¿Sirve para sus proyectos?
No.
Por qué: Este material es solo la configuración interna de pruebas automáticas del repositorio google-gemini/gemini-cli. No es una herramienta, modelo ni API que se pueda conectar a proyectos personales de IA, apps web o automatizaciones. Solo sería útil si el usuario quiere copiar ideas de seguridad para sus propios flujos de GitHub Actions, pero no aporta funcionalidad de IA directa.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
