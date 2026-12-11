# google-gemini/gemini-cli

_Se revisaron los cambios: 3 commits, 17 archivos._

EN UNA LÍNEA: Actualización de seguridad interna en el agente de terminal de Gemini que protege los reportes de error y refuerza el control de comandos de Git.
UTILIDAD: Baja

## Qué es
Es `gemini-cli`, una herramienta oficial de Google en código abierto para interactuar con la IA de Gemini directamente desde la línea de comandos (terminal).

## Qué cambió
Se agregaron tres correcciones de seguridad internas:
- **Protección de reportes de error:** Los reportes de fallos (que pueden incluir el historial de las conversaciones) antes se guardaban en la carpeta temporal general del sistema. Ahora se guardan en la carpeta privada del usuario, con permisos de lectura exclusivos para él, y se programó una limpieza automática que borra reportes con más de 7 días de antigüedad.
- **Corrección en rutas de Linux/Mac:** Se arregló la lectura de barras invertidas (`\`) en sistemas POSIX para que no confunda carpetas hermanas con subcarpetas cuando un archivo tiene ese carácter en su nombre.
- **Bloqueo de comandos Git inseguros:** Se reforzó el sistema para detectar comandos de Git que intenten ejecutarse ocultos dentro de llamadas como `bash -lc`, PowerShell o `cmd.exe`. Si el proyecto no está marcado como de confianza, el sistema obligará a pedir confirmación al usuario antes de ejecutarlos.

## Cosas útiles
- **Código de limpieza por fecha:** La función `deleteExpiredFiles` en `packages/cli/src/utils/logCleanup.ts` es un buen ejemplo en TypeScript para buscar y borrar archivos temporales con más de 7 días de antigüedad.
- **Lógica de resolución segura de rutas:** La función `resolvePathFollowingSymlinks` en `packages/core/src/sandbox/utils/commandSafety.ts` sirve como referencia técnica para verificar si una ruta se escapa de una carpeta permitida usando accesos directos (enlaces simbólicos).
- *Nota:* Esta actualización no incluye modelos nuevos, ni APIs gratuitas adicionales.

## Avisos
- **Licencia:** Apache 2.0 (código abierto).
- **Costos y límites:** Para usar el agente completo se necesita acceso a la API de Gemini de Google (puede requerir cuenta y estar sujeta a límites de uso o cobros según el plan de Google).
- **Riesgo previo:** En versiones anteriores en sistemas compartidos (donde varios usuarios usan la misma máquina), los reportes de error en la carpeta temporal podían quedar expuestos a otros usuarios locales.

## ¿Sirve para sus proyectos?
No.
**Por qué:** Los cambios revisados son parches internos de seguridad y mantenimiento para la herramienta de terminal de Google. No aportan conectores de API que puedas importar directamente en tus apps web, ni modelos propios para correr en local, ni librerías para crear tus propias automatizaciones independientes. Solo te afecta si ya usas `gemini-cli` en tu día a día desde la terminal.
