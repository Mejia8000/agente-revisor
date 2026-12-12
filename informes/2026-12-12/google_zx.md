# google/zx

_Se leyeron 10,024 de 10,024 líneas de código._

EN UNA LÍNEA: Herramienta para escribir scripts y automatizaciones en JavaScript o TypeScript ejecutando comandos de terminal de forma fácil y segura.
UTILIDAD: Alta

## Qué es
Es una herramienta y librería creada dentro de Google (versión 8.9.0 según el código) que permite reemplazar los scripts tradicionales de consola (Bash o PowerShell) por código en JavaScript o TypeScript.
* Permite lanzar comandos del sistema operativo usando una sintaxis sencilla: ``await $`comando` ``.
* Se encarga automáticamente de proteger y escapar los textos y variables para que no fallen por espacios o caracteres extraños.
* Incluye herramientas populares ya listas para usar sin tener que instalarlas por separado: manipulación de archivos (`fs-extra`), colores en la terminal (`chalk`), llamadas de red (`fetch`), lectura de variables de configuración (`dotenv`), análisis de argumentos (`minimist`), pausas (`sleep`), reintentos (`retry`), menús interactivos (`question`) y animaciones de carga (`spinner`).

## Qué hay nuevo
* **Ejecución directa de archivos Markdown:** Puede leer y ejecutar bloques de código JavaScript y Bash directamente desde archivos `.md`.
* **Empaquetado ultra ligero:** Incluye una variante reducida (`zx@lite`) que solo incluye el núcleo básico sin utilidades extra.
* **Compatibilidad ampliada:** Funciona en Node.js, Bun, Deno (1.x y 2.x) y entornos web virtuales (WebContainer).
* **Mejoras en tuberías (pipes):** Conexión directa entre la salida de un comando o una descarga web (`fetch`) hacia otro comando o archivo en disco mediante `.pipe()`.
*(Nota sobre versiones anteriores: no hay un historial de cambios previo en los archivos para comparar qué funciones exactas se agregaron en esta versión puntual; esto queda sin confirmar).*

## Cosas útiles
* **Herramientas listas sin costo:** No requiere pagar nada ni configurar APIs externas.
* **Llamadas a APIs con tuberías:** Puedes descargar datos de una URL y pasarlos directamente a un comando de consola:
  ```js
  await fetch('https://api.github.com').pipe($`cat`)
  ```
* **Manejo de reintentos y esperas (útil para APIs inestables):**
  ```js
  // Reintenta hasta 5 veces con pausas si la llamada falla
  const respuesta = await retry(5, expBackoff(), async () => {
    return await fetch('https://tu-api.com/datos')
  })
  ```
* **Ejecución en paralelo:**
  ```js
  // Ejecuta varias tareas a la vez
  await Promise.all([
    $`sleep 1; echo "Tarea 1 lista"`,
    $`sleep 2; echo "Tarea 2 lista"`
  ])
  ```
* **Preguntar datos al usuario por consola:**
  ```js
  const clave = await question('Introduce tu clave API: ')
  echo(`Guardando clave: ${clave}`)
  ```

## Avisos
* **Requisitos:** Requiere tener instalado Node.js (versión 12.20 o superior), Bun (>= 1.0.0) o Deno. Funciona en Windows, Mac y Linux.
* **Licencia:** Apache-2.0 (código abierto, gratuita y de uso comercial permitido).
* **Soporte:** El proyecto incluye un aviso formal indicando que *no es un producto con soporte oficial de Google*.
* **Riesgos:** Ejecuta comandos reales en tu computadora o servidor. Si automatizas comandos destructivos (como borrar archivos) o ejecutas scripts descargados de internet mediante su opción remota, existe riesgo de alterar o dañar tu sistema.

## ¿Sirve para sus proyectos?
**Sí.** Es muy útil para tu área de **automatizaciones** y tareas de apoyo en tus apps web y proyectos de IA:
1. **Automatización:** Es ideal para crear tareas programadas, respaldos de base de datos o scripts de despliegue sin lidiar con la complejidad de la sintaxis de Bash.
2. **Proyectos con IA:** Sirve como "pegamento" técnico. Puedes usarlo para descargar modelos, iniciar servidores locales de IA mediante línea de comandos (como Ollama o Whisper) y manejar errores o reintentos cuando conectas con APIs gratuitas que tengan límites de tráfico.
*(Aclaración: No contiene modelos de IA por sí mismo ni es un creador de páginas web, es únicamente un motor para automatizar tareas y scripts).*
