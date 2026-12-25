# google-gemini/cookbook

_Se revisaron los cambios: 3 commits, 6 archivos._

EN UNA LÍNEA: Actualización de ejemplos y guías de Gemini que corrigen errores al consultar tareas por lotes y mejoran el cálculo de costos con memoria caché.

UTILIDAD: Media

## Qué es
Es el repositorio oficial de recetas y guías de código de Google Gemini. Contiene ejemplos prácticos en cuadernos interactivos (Jupyter Notebooks) para aprender a usar sus modelos, funciones y herramientas de programación.

## Qué cambió
* **Corrección en tareas por lotes (Batch):** Se añadió la verificación del estado de expiración (`JOB_STATE_EXPIRED`). Antes, si una tarea por lotes caducaba, el código se quedaba esperando en un bucle infinito; ahora se detiene correctamente. Además, se asegura de que los resultados correspondan a su modelo correcto si alguna tarea falla.
* **Cálculo de costos con caché:** Se actualizó el ejemplo que estima costos de la API para incluir descuentos por "tokens en caché" (texto repetido que la IA guarda para procesar más rápido y barato) y tarifas especiales para textos de más de 200.000 tokens.
* **Actualización de texto y dependencias:** Se corrigieron explicaciones sobre los descuentos de caché y se actualizó una librería interna de Node.js (`qs` de la versión 6.16.0 a 6.17.2) en una carpeta de ejemplos.

## Cosas útiles
* **Código de monitoreo y costos:** Hay una clase en Python lista para copiar que te permite calcular cuánto estás consumiendo en llamadas a la API según la cantidad de texto generado y en caché.
* **Código para tareas por lotes:** Ejemplos para mandar muchas peticiones juntas a la API de Gemini y esperar los resultados sin que el programa se quede trabado.

## Avisos
* **Costos:** Muchas funciones de Gemini tienen un plan gratuito básico, pero el uso intensivo, textos gigantes y el guardado en caché avanzado suelen requerir una cuenta de pago (sin confirmar si todas las funciones por lotes aplican al nivel gratuito).
* **Riesgo:** Si utilizas código anterior de este repositorio para tareas por lotes, revísalo para evitar que tu aplicación se quede congelada esperando tareas que ya expiraron.
* **Requisitos:** Requiere una clave de API de Google Gemini (Google AI Studio) y programar principalmente en Python.

## ¿Sirve para sus proyectos?
**Sí.** Es muy útil si en tus proyectos personales, apps web o automatizaciones necesitas conectarte a la API de Gemini. Los fragmentos de código te sirven para copiar y pegar la lógica de conexión, evitar bucles infinitos en tareas largas y medir el gasto de tokens para mantenerte dentro de los límites gratuitos. Si solo usas modelos propios instalados en tu computadora y no usas la API de Google, no te servirá.
