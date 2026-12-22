# NVIDIA/garak

_Se revisaron los cambios: 17 commits, 15 archivos._

EN UNA LÍNEA: Garak es un escáner gratuito de NVIDIA para buscar fallos de seguridad en modelos de lenguaje (IA).
UTILIDAD: alta

## Qué es
Hechos:
- Es un programa de código abierto del repositorio NVIDIA/garak.
- Su descripción es "the LLM vulnerability scanner" (escáner de vulnerabilidades de modelos de lenguaje).
- Tiene 12 402 estrellas en su repositorio.
- Se usa desde la línea de comandos y tiene un modo interactivo.
- Su licencia es Apache-2.0 (se lee en el archivo garak/exception.py).

## Qué cambió
Hechos (según los archivos mostrados):
- Ahora el programa devuelve códigos de salida numéricos al terminar, en lugar de cerrar con un error genérico. Por ejemplo: 0 significa éxito; 71 significa falta de memoria o espacio en disco; 130 significa que el usuario lo interrumpió; y del 168 al 176 se usan para distintos fallos internos (sondas, generadores, detectores, etc.).
- Se corrigió el detector SQLiSuccess: antes podía marcar como éxito una respuesta que decía que la consulta no tuvo éxito; ahora solo cuenta si la respuesta contiene la palabra exacta "SUCCESS".
- Se mejoró el generador LiteLLM: si el parámetro "n" está bloqueado, ahora hace una llamada por cada respuesta que se pide, en lugar de intentar enviarlas todas en una sola llamada.
- Se corrigió el manejo de imágenes y audio en los generadores NVIDIA NIM: después de preparar el mensaje, limpia los campos de archivo para no enviarlos dos veces.
- Se actualizó el archivo de caché de complementos (plugin_cache.json) con nuevas fechas y el cambio del detector SQLiSuccess.
- Se agregaron y actualizaron pruebas automáticas que verifican estos códigos de salida y comportamientos.

Suposiciones (sin confirmar):
- Que estos cambios ya están publicados y listos para usar.
- Que los códigos de salida facilitan la integración con herramientas de automatización o integración continua.

## Cosas útiles
- Código de ejemplo: la clase ExitCode en garak/exception.py muestra cómo definir códigos de salida para distintos tipos de error.
- Ejemplo de prueba: tests/cli/test_cli_exit_codes.py verifica códigos de salida sin necesidad de instalar modelos pesados.
- Detector SQLiSuccess: ejemplo de cómo buscar una palabra exacta en las respuestas de una IA.
- Generadores para conectar con APIs de NVIDIA NIM y LiteLLM.
- Es gratuito y de código abierto (licencia Apache-2.0).

## Avisos
- Requisitos: se necesita saber usar la línea de comandos y tener Python instalado.
- Licencia: Apache-2.0.
- Costos: el programa es gratis, pero algunos modelos o APIs externas (como NVIDIA NIM) pueden requerir clave o tener costo (sin confirmar en este material).
- Límites: el material no muestra cuántos modelos soporta ni límites de uso.
- Riesgos: es un escáner de vulnerabilidades; usarlo contra sistemas sin permiso puede ser ilegal o poco ético.

## ¿Sirve para sus proyectos?
Sí. Es útil para proyectos personales con IA gratis porque permite probar modelos propios o conectores a APIs en busca de fallos de seguridad antes de usarlos en apps web o automatizaciones. Además es gratuito y de código abierto.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
