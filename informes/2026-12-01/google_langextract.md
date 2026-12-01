# google/langextract

_Se revisaron los cambios: 1 commits, 4 archivos._

EN UNA LÍNEA: Esta librería de Python extrae datos organizados de textos comunes usando inteligencia artificial y corrige un error donde varias copias compartían la misma configuración por defecto.

UTILIDAD: alta

## Qué es
- langextract es una librería de Python creada por Google.
- Sirve para obtener información estructurada (por ejemplo, en formato JSON o YAML) a partir de textos sin formato, usando modelos de lenguaje (IA).
- Incluye una forma de ver visualmente los resultados y vincula cada dato extraído con el texto original.
- El repositorio tiene 39 420 estrellas.

## Qué cambió
- Se corrigió un error de programación en dos archivos: `langextract/providers/ollama.py` y `langextract/resolver.py`.
- El problema era que el parámetro `constraint` usaba un objeto compartido como valor por defecto. Ahora su valor por defecto es `None`, y se crea un objeto nuevo para cada uso si no se entrega uno.
- Se agregaron pruebas automáticas para comprobar que cada instancia tiene su propio objeto y que no se comparten entre sí.
- En el archivo de Ollama se eliminó una línea que asignaba directamente ese parámetro a una variable interna.

## Cosas útiles
- Es una herramienta pública de Google para trabajar con modelos de lenguaje (sin confirmar si es completamente gratuita o cuál es su licencia).
- Se puede conectar con Ollama y otros modelos de lenguaje mediante API.
- El código de las pruebas se puede copiar y reutilizar para crear extractores propios.
- Soporta resultados en formato JSON o YAML.

## Avisos
- Se necesita saber programar en Python.
- Se necesita acceso a un modelo de lenguaje o a una API como Ollama; el material no indica si hay costos (sin confirmar).
- El material no muestra la licencia ni los términos de uso (sin confirmar).
- Los cambios de esta revisión son correcciones internas, no funciones nuevas para el usuario.
- No se mencionan límites de uso ni riesgos de seguridad en este material (sin confirmar).

## ¿Sirve para sus proyectos?
Sí. Puede servir para proyectos personales con IA gratis, conectores a APIs y automatizaciones, porque permite extraer datos organizados de textos usando modelos de lenguaje, lo cual es útil en apps web y flujos automáticos. Sin confirmar que sea gratuito en todos los casos.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
