# NVIDIA/garak

_Se revisaron los cambios: 9 commits, 8 archivos._

EN UNA LÍNEA: NVIDIA actualizó garak, su escáner de vulnerabilidades para modelos de lenguaje, con listas más claras y correcciones en el manejo de intentos vacíos.
UTILIDAD: media
## Qué es
Hecho: garak es un programa de NVIDIA para buscar problemas de seguridad en modelos de lenguaje (LLM).
Hecho: su repositorio público tiene 12.847 estrellas.
Hecho: funciona con pruebas (probes), detectores (detectors) y modificaciones de entrada (buffs).
Suposición (sin confirmar): es gratuito y de código abierto.
## Qué cambió
Hecho: los comandos --list_detectors y --list_buffs ahora muestran una tabla en formato Markdown con descripciones si se agrega la opción -v.
Hecho: las listas de probes, detectores y buffs incluyen una columna que indica si están activos (✅ o 💤) y una columna de descripción.
Hecho: se corrigió un error para que el programa salte las pruebas con intención vacía o nula en lugar de fallar.
Hecho: se corrigió la búsqueda de detectores por intención para evitar errores cuando la intención no existe.
Hecho: se agregaron pruebas automáticas para las nuevas tablas, filtros y detectores de contenido tóxico.
Hecho: se actualizó una fecha de modificación en el archivo de caché de complementos.
Suposición (sin confirmar): estos cambios hacen la herramienta más fácil de usar.
Suposición (sin confirmar): el cambio de fecha significa que se actualizó un complemento recientemente.
## Cosas útiles
Hecho: comandos de ejemplo: --list_detectors -v y --list_buffs -v para ver tablas con descripciones.
Hecho: código de pruebas en Python (pytest) que se puede reutilizar para filtrar complementos y probar detectores de contenido tóxico.
Hecho: listado de complementos disponibles: detectores, buffs, generadores y probes.
Suposición (sin confirmar): estos ejemplos de código se pueden copiar y usar en otros proyectos.
## Avisos
Hecho: es software de NVIDIA; el material no muestra la licencia, por lo que hay que revisarla antes de usarlo.
Hecho: el archivo de caché menciona dependencias extra (extra_dependency_names), lo que puede requerir instalaciones adicionales.
Hecho: algunas pruebas de detectores de toxicidad solo funcionan con textos en inglés (lang="en").
Suposición (sin confirmar): es gratis para uso personal.
Suposición (sin confirmar): no tiene costos ocultos.
## ¿Sirve para sus proyectos?
Sí. Sirve para proyectos personales con IA gratis porque permite probar modelos propios o conectores a APIs en busca de problemas de seguridad. Puede ser menos útil para apps web y automatizaciones generales, ya que está enfocado en escanear modelos de lenguaje, no en crear páginas web ni automatizar tareas.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
