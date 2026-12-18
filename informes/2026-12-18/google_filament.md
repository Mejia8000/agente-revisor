# google/filament

_Se revisaron los cambios: 3 commits, 27 archivos._

EN UNA LÍNEA: Google actualizó Filament, un motor de renderizado 3D en tiempo real, para aceptar cambios de imagen solo en pruebas específicas y mejorar cómo envía datos a la tarjeta gráfica.

UTILIDAD: media

## Qué es
Filament es un motor de renderizado gráfico de Google que funciona en Android, iOS, Windows, Linux, macOS, WebGPU y WebGL2. Sirve para dibujar gráficos 3D con iluminación y materiales realistas en tiempo real.

## Qué cambió
Hechos (lo que muestra el material):
- Se agregó una opción en las pruebas automáticas de renderizado para aceptar nuevas imágenes de referencia solo en las pruebas que el programador elija, usando la etiqueta RDIFF_ACCEPT_NEW_GOLDENS=<filtro> en el mensaje del commit.
- Se agregó validación estricta de esa etiqueta, tanto en Python como en JavaScript, para evitar errores de escritura o comandos peligrosos.
- Se agregó un script nuevo (plan_renders.py) que decide si una plataforma tiene algo que renderizar antes de construir todo.
- Se cambió el código interno de Filament para subir datos a la tarjeta gráfica (buffers de huesos, luces, froxeles y pesos de morph) sin esperar a que la GPU termine tareas previas, cuando es seguro hacerlo.
- Se actualizó la documentación de las pruebas de renderizado.
- Se agregaron muchas pruebas automáticas para el nuevo comportamiento.

Suposiciones (sin confirmar):
- Que los cambios de subida de datos a la GPU mejoran el rendimiento en la práctica.
- Que la nueva etiqueta de commit se usará correctamente por los colaboradores.

## Cosas útiles
(modelos, APIs o herramientas gratis, ejemplos de código que se puedan reutilizar)
- Código de ejemplo para filtrar pruebas de renderizado: --test_filter y --accept_filter en test/renderdiff.
- Parser de etiquetas de commit en Python (commit_msg.py) y JavaScript (check_tag_parser.js) que se puede reutilizar para validar mensajes de commit.
- Funciones utilitarias en test/renderdiff/src/utils.py para procesar filtros de pruebas.
- Ejemplos de vectores de prueba para mensajes de commit (commit_msg_vectors.json).
- Algunos archivos nuevos indican licencia Apache 2.0 en sus encabezados.

## Avisos
(requisitos, licencia, costos, límites, riesgos)
- Requisitos: se necesita conocimiento de C++, Python, JavaScript y GitHub Actions para usar estos cambios.
- Costos: el material menciona un runner de ARM de pago en GitHub Actions para ciertas pruebas.
- Límites: el filtro de pruebas usa una sintaxis específica (fnmatch); un filtro mal escrito falla la prueba automática.
- Riesgos: aceptar imágenes de referencia sin revisar puede ocultar errores visuales; el material advierte que nada verifica los nuevos goldens antes de que se integren.
- Licencia: el material no incluye el archivo LICENSE del repositorio, solo encabezados de Apache 2.0 en algunos archivos nuevos (sin confirmar para todo el proyecto).

## ¿Sirve para sus proyectos?
(sus proyectos: proyectos personales con IA gratis (conectores a APIs, modelos propios), apps web y automatizaciones). Di sí o no y por qué.
No. Filament es un motor de renderizado 3D, no una herramienta de inteligencia artificial ni de conectores a APIs. Aunque soporta WebGL2 y WebGPU para apps web, es complejo y está enfocado en gráficos 3D avanzados, por lo que no es útil para proyectos personales de IA gratis ni para automatizaciones generales.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
