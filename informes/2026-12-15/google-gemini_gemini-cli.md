# google-gemini/gemini-cli

_Se revisaron los cambios: 3 commits, 27 archivos._

EN UNA LÍNEA: Correcciones de seguridad en el filtro de comandos de terminal y mejoras de privacidad al exportar errores con agentes secundarios.
UTILIDAD: Baja

## Qué es
Es el repositorio de **gemini-cli**, una herramienta oficial para interactuar con los modelos de inteligencia artificial de Google Gemini directamente desde la línea de comandos de tu computadora.

## Qué cambió
- **Reporte de errores más seguro (`/bug`):** Ahora, si usas el comando para reportar un fallo, se recopila un resumen del trabajo de los subagentes (agentes secundarios) ocultando automáticamente datos sensibles (claves de API de Google, OpenAI, Anthropic, GitHub, AWS, contraseñas en enlaces web y certificados privados). Además, se limita el archivo a un máximo de 512 KB para no saturar memoria.
- **Mayor seguridad al ejecutar comandos (`base64`):** Se taparon huecos en el sistema que analiza si un comando es seguro. Ahora valida con detalle opciones de `base64` (como `-o`, `--output` o `-i`) para evitar que el modelo intente leer o escribir archivos privados fuera de la carpeta de trabajo del proyecto.
- **Estado de procesos en segundo plano:** La herramienta para listar procesos en segundo plano (`list_background_processes`) ahora muestra de forma clara si un proceso terminó por un código de salida normal o porque fue detenido por una señal del sistema (como ser forzado a cerrarse).
- **Control de subagentes:** El sistema ahora conserva la identificación (`agentId`) y los errores de los subagentes incluso si la tarea falla, se cancela o se rota la sesión interna.

## Cosas útiles
- **Código para ocultar contraseñas y claves de API:** El archivo `packages/core/src/utils/agent-sanitization-utils.ts` contiene funciones útiles (`sanitizeErrorMessage`, `isSensitiveKey`) para detectar y censurar automáticamente claves privadas, tokens y credenciales en textos antes de guardarlos en bases de datos o mostrarlos en pantalla.
- **Validación de comandos seguros:** En `packages/core/src/sandbox/utils/commandSafety.ts` hay lógica que puedes revisar si necesitas crear una automatización que ejecute comandos en la terminal y quieras evitar que la IA toque archivos fuera de una carpeta permitida.

## Avisos
- **Requisitos:** Requiere Node.js y TypeScript para ejecutarse o compilarse.
- **Licencia:** Apache-2.0 (código abierto permisivo).
- **Costos:** La herramienta es gratuita, pero conectarse a los modelos de Gemini depende de los límites de uso de tu cuenta o clave de Google AI Studio (sin confirmar costos específicos fuera de los planes habituales de Google).
- **Privacidad:** Aunque el sistema censura datos conocidos, el propio código advierte que la eliminación de secretos es de "mejor esfuerzo" (*best-effort*), por lo que siempre debes revisar cualquier reporte antes de compartirlo públicamente.

## ¿Sirve para sus proyectos?
No. Es una aplicación completa de terminal para interactuar con Gemini como usuario final, no una biblioteca pensada para integrarse dentro de tus propias páginas web o conectores. Solo te resultaría útil si deseas copiar fragmentos específicos de código (como sus filtros para limpiar contraseñas y vigilar comandos de consola en automatizaciones).
