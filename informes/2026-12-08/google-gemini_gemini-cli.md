# google-gemini/gemini-cli

_Se revisaron los cambios: 1 commits, 6 archivos._

EN UNA LÍNEA: Se eliminaron npm y npx de la imagen de Docker por defecto de Gemini CLI para hacerla más ligera, y se agregaron mejores mensajes de error y guías para reactivarlos.

UTILIDAD: Media

## Qué es
Es la herramienta oficial de línea de comandos (terminal) de Google para interactuar y automatizar tareas con los modelos de inteligencia artificial Gemini. Cuenta con un sistema de "entorno aislado" (sandbox) usando contenedores Docker para ejecutar comandos de forma segura.

## Qué cambió
* **Imagen de Docker más ligera:** Por defecto ya no vienen preinstaladas las herramientas `npm` ni `npx` dentro del contenedor de pruebas (el parámetro `INCLUDE_NPM` cambió a falso).
* **Mejores avisos de error:** Si intentas ejecutar un servidor o comando que use `npm` o `npx` dentro del contenedor, el sistema detecta que falta y muestra un mensaje claro con el enlace a la solución en lugar de un error genérico.
* **Documentación:** Se añadieron instrucciones paso a paso para que quien necesite `npm` o `npx` pueda crear su propia imagen de Docker o activarlo al compilar.

## Cosas útiles
* **Ejemplo para personalizar Docker:** Se incluye un ejemplo de archivo `Dockerfile` para volver a incorporar `npm` y `npx` desde la imagen oficial de Node.js 22.
* **Configuración JSON reutilizable:** Muestran cómo configurar el archivo `settings.json` para indicarle a la herramienta que use una imagen personalizada de Docker.

## Avisos
* **Riesgo de errores en automatizaciones existentes:** Si tenías configurado Gemini CLI en Docker y ejecutabas comandos como `npm test`, `npm run` o servidores de herramientas (MCP) mediante `npx`, dejarán de funcionar hasta que uses una imagen personalizada.
* **Requisitos:** Requiere tener instalado Docker o Podman si decides usar el modo de ejecución aislada.
* **Costos y límites:** El código del repositorio es abierto, pero el uso del modelo de IA depende de la API de Google Gemini (la cual puede tener cuotas gratuitas limitadas o costos según el uso, *sin confirmar en este cambio específico*).

## ¿Sirve para sus proyectos?
**Sí.** Sirve si quieres crear automatizaciones por consola conectadas a la API de Gemini de forma gratuita o controlada. Sin embargo, ten en cuenta que este cambio específico no añade conectores nuevos ni soporte para modelos propios locales; únicamente modifica cómo funciona el entorno de pruebas en Docker si usas herramientas basadas en Node.js/npm.
