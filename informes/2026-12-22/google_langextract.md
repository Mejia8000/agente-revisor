# google/langextract

_Se revisaron los cambios: 2 commits, 9 archivos._

EN UNA LÍNEA: Se actualizó langextract, una librería de Python para extraer datos estructurados de texto con IA, con mejoras de seguridad en YAML y límites en el alineamiento de texto.

UTILIDAD: media

## Qué es
Hechos:
- Es una librería de Python.
- Extrae información estructurada de texto no estructurado usando modelos de lenguaje (LLMs).
- Vincula cada dato extraído con su ubicación exacta en el texto original.
- Incluye visualización interactiva.
- Tiene 39.766 estrellas según el repositorio.

Suposiciones: ninguna confirmada en el material.

## Qué cambió
Hechos:
- Se bloquearon los aliases de YAML (por ejemplo, *alias) para evitar ataques de denegación de servicio por expansión de datos (DoS).
- Se creó una función segura para leer YAML (safe_load_yaml) y una forma de escribir YAML sin aliases ni referencias circulares.
- Se aplicó esa lectura segura en el procesamiento de salidas del modelo, plantillas de prompts y respuestas.
- Se agregaron límites al alineamiento difuso (LCS) que busca coincidencias entre la extracción y el texto original:
  - Máximo 256 tokens en la extracción.
  - Máximo 25.000.000 de operaciones de cálculo.
  - Se verifica antes si hay suficientes palabras en común para no hacer cálculos innecesarios.
- Si se supera un límite, el alineamiento se salta con una advertencia y el dato queda sin alinear.
- Se limpian metadatos viejos de alineamiento antes de volver a procesar.
- Se agregaron pruebas automáticas para estos cambios.

Suposiciones (sin confirmar):
- Que estos cambios evitan que el programa se ralentice o consuma demasiada memoria con textos muy largos.

## Cosas útiles
(modelos, APIs o herramientas gratis, ejemplos de código que se puedan reutilizar)
Hechos:
- Función safe_load_yaml para leer YAML de forma segura.
- Clase para generar YAML sin aliases ni referencias circulares.
- Soporte para salidas en JSON y YAML.
- Ejemplos de código en los archivos de prueba que muestran cómo rechazar aliases YAML y cómo probar los límites de alineamiento.

Suposiciones (sin confirmar):
- Que estos ejemplos se pueden copiar y usar en otros proyectos.

Modelos, APIs o herramientas gratis: el material no menciona modelos ni APIs específicas gratuitas.

## Avisos
(requisitos, licencia, costos, límites, riesgos)
Hechos:
- Requiere Python para usarse.
- Requiere un modelo de lenguaje (LLM) externo para funcionar.
- Las plantillas y salidas en YAML que usen aliases ahora causarán error.
- El alineamiento difuso se omite automáticamente si la extracción tiene más de 256 tokens o si el cálculo supera 25 millones de operaciones.

Suposiciones (sin confirmar):
- Que la librería es gratuita.
- Cuál es su licencia.
- Cuáles son los costos de usar LLMs con ella.
- Requisitos mínimos de versión de Python o hardware.

## ¿Sirve para sus proyectos?
(sus proyectos: proyectos personales con IA gratis (conectores a APIs, modelos propios), apps web y automatizaciones). Di sí o no y por qué.

Sí. Es una librería de Python para extraer datos de texto con modelos de lenguaje, lo que encaja con conectores a APIs, modelos propios y automatizaciones de apps web. Sin embargo, se necesita un LLM por separado y no se confirma en el material que la librería ni los modelos sean gratuitos.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
