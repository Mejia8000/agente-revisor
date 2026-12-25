# google/wireit

_Se revisaron los cambios: 4 commits, 4 archivos._

EN UNA LÍNEA: Correcciones en la documentación sobre cómo activar el modo de observación de cambios de archivos y enlaces de ayuda.

UTILIDAD: Media

## Qué es
Es una herramienta de Google diseñada para proyectos que usan Node.js (con npm, pnpm o yarn). Sirve para hacer que los comandos y scripts de desarrollo sean más rápidos e inteligentes, evitando volver a procesar tareas que no han cambiado y ejecutando scripts en paralelo o en cadena.

## Qué cambió
Solo hubo cambios en la documentación y textos de ayuda:
- **Corrección de comandos para vigilar cambios (*watch mode*):** Se documentó que para activar el modo de observación continua se debe usar una variable de entorno (`WIREIT_WATCH=true` en terminales tipo POSIX/Linux/Mac, o `$env:WIREIT_WATCH = 'true'` en Windows PowerShell), en lugar de pasarle argumentos directos a npm como se indicaba antes.
- **Corrección de tipos:** En la tabla de configuración se corrigió que la propiedad `service` puede ser booleana o un objeto (`boolean | object`), no únicamente un booleano.
- **Enlaces corregidos:** Se arreglaron enlaces de la documentación dentro del archivo `schema.json` que apuntaban a secciones desactualizadas.

## Cosas útiles
Ejemplos de comandos documentados para activar la ejecución automática tras cambios en archivos:
- En Linux / macOS / Bash:
  ```sh
  WIREIT_WATCH=true npm run <script>
  ```
- En Windows (PowerShell):
  ```powershell
  $env:WIREIT_WATCH = 'true'
  npm run <script>
  # Para desactivarlo más tarde:
  Remove-Item Env:WIREIT_WATCH
  ```

## Avisos
- **Requisitos:** Requiere un entorno de Node.js con gestores de paquetes como npm, pnpm o yarn.
- **Límites:** Esta actualización no incluye funciones de código nuevas ni mejoras de rendimiento; solo aclara instrucciones existentes que estaban mal explicadas o desactualizadas.
- **Licencia y costos:** Es de uso gratuito y de código abierto (licencia exacta no especificada en este paquete de cambios; sin confirmar).

## ¿Sirve para sus proyectos?
Sí. Aunque no incluye funciones ni modelos de Inteligencia Artificial, sirve directamente para tus **aplicaciones web** y **automatizaciones** construidas con JavaScript o TypeScript. Te permite encadenar tareas de compilación, observar cambios de archivos para recargar el código y no perder tiempo repitiendo procesos que ya están listos.
