# google/wireit

_Se leyeron 15,000 de 38,107 líneas de código. (límite de 15,000; súbalo en fuentes.json)_

EN UNA LÍNEA: Wireit es una herramienta gratuita de Google que acelera los scripts de npm, pnpm y yarn al guardar en caché resultados y ejecutar solo lo que cambió.

UTILIDAD: media

## Qué es
Hechos:
- Es un paquete de npm llamado wireit, creado por Google.
- Mejora los comandos de `npm run` sin reemplazarlos.
- Se configura en el archivo `package.json`, en una sección llamada `wireit`.
- Funciona con npm, pnpm, yarn y `node --run`.
- Requiere Node versión 18 o superior.
- Funciona en Linux, macOS y Windows.
- Tiene licencia Apache-2.0, que permite uso gratuito y comercial.
- Tiene 6438 estrellas en GitHub.

## Qué hay nuevo
El material no incluye una lista de novedades recientes ni un registro de cambios; solo describe las funciones actuales del repositorio.

## Cosas útiles
- Paquete gratuito para instalar con npm: `wireit`.
- Extensión gratuita para Visual Studio Code: `google.wireit`.
- Ejemplos de configuración para TypeScript y ESLint en `package.json`.
- Ejemplo de flujo de trabajo para GitHub Actions que activa la caché remota.
- Caché local automática en la carpeta `.wireit` de cada proyecto.
- Caché remota gratuita en GitHub Actions para usuarios de GitHub.
- Código fuente disponible bajo licencia Apache-2.0.

## Avisos
Requisitos:
- Tener Node 18 o superior instalado.
- Usar npm, pnpm, yarn o `node --run` para ejecutar scripts.
- Agregar y mantener una sección `wireit` en `package.json`.

Licencia:
- Apache-2.0 (permisiva, permite uso gratuito en proyectos personales y comerciales).

Costos:
- El paquete es gratuito.
- La caché local ocupa espacio en disco; por defecto guarda hasta 10 entradas por script.
- La caché en GitHub Actions es gratuita, pero GitHub borra las entradas después de 7 días o si el uso total supera los 10 GB.

Límites:
- No es una herramienta de inteligencia artificial ni se conecta a APIs de IA.
- Los scripts configurados como servicios (procesos largos) no pueden tener archivos de salida.
- En entornos de integración continua (CI), la caché local está desactivada por defecto.

Riesgos:
- Si la configuración está mal, Wireit podría omitir pasos necesarios o usar una caché desactualizada.
- El uso de caché remota depende de tener una cuenta y flujo de trabajo en GitHub Actions.

## ¿Sirve para sus proyectos?
Sí para apps web y automatizaciones que usen scripts de npm, pnpm o yarn, porque Wireit acelera construcciones, pruebas y tareas repetitivas. No directamente para proyectos personales con IA gratis, porque el material no muestra que Wireit conecte a APIs de IA ni gestione modelos propios; solo podría servir si esos proyectos ejecutan modelos o pruebas mediante scripts de npm (sin confirmar).

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
