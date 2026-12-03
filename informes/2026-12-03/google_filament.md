# google/filament

_Se revisaron los cambios: 1 commits, 5 archivos._

EN UNA LÍNEA: Google actualizó su motor de renderizado 3D Filament para que revise que los materiales usen correctamente los espacios de textura y memoria.
UTILIDAD: baja
## Qué es
Filament es un motor de renderizado en tiempo real. Dibuja gráficos 3D con iluminación realista. Funciona en Android, iOS, Windows, Linux, macOS, WebGPU y WebGL2. El repositorio tiene más de 20 mil estrellas en GitHub.

## Qué cambió
Hechos (lo que muestra el material):
- Se agregó validación en el código que lee materiales (MaterialDefinition.cpp): ahora rechaza materiales si el bloque de interfaz de sampler (SIB) no existe o si sus enlaces (bindings) no coinciden con el diseño del conjunto de descriptores.
- Se agregaron funciones para validar tipos y formatos de sampler (MaterialParser.cpp): revisa que el tipo sea válido (2D, cubemap, 3D, externo, etc.), que el formato sea válido (entero, sin signo, flotante, sombra) y que tipo y formato combinen correctamente.
- Se agregaron controles de límites en DescriptorSet.cpp: al asignar un buffer o un sampler, el programa verifica que el número de enlace no se pase del tamaño permitido.
- Se agregaron pruebas automáticas que intentan cargar materiales con enlaces inválidos, nombres vacíos, demasiados campos o tipos incorrectos, y verifican que el motor los rechace.

Suposiciones (sin confirmar):
- Estos cambios evitan que el programa se cierre o falle al leer materiales mal hechos.
- El impacto en la velocidad del motor es muy pequeño.

## Cosas útiles
(modelos, APIs o herramientas gratis, ejemplos de código que se puedan reutilizar)
- Código de ejemplo en C++ para validar enlaces de texturas y materiales antes de usarlos.
- Pruebas listas para copiar (usando Google Test) que detectan materiales con enlaces duplicados o fuera de rango.
- Motor de renderizado multiplataforma con código abierto en GitHub (se puede descargar y usar, según lo visible en el repositorio).

## Avisos
(requisitos, licencia, costos, límites, riesgos)
- Requisitos: se necesita saber programar en C++ y tener conocimientos de gráficos 3D para integrarlo (esto se infiere por ser un motor de renderizado, no está escrito explícitamente en el cambio).
- Licencia: no se menciona la licencia en este material (sin confirmar si es gratis sin restricciones).
- Costos: no se mencionan costos en este material.
- Límites: este cambio solo agrega validaciones; no agrega nuevas funciones de renderizado para el usuario final.
- Riesgos: al ser solo un commit de un proyecto grande, no se sabe si todos los tests pasan en todas las plataformas (sin confirmar).

## ¿Sirve para sus proyectos?
(sus proyectos: proyectos personales con IA gratis (conectores a APIs, modelos propios), apps web y automatizaciones). Di sí o no y por qué.
No. Sus proyectos se centran en IA gratis, conectores a APIs, modelos propios, apps web y automatizaciones. Filament es un motor de gráficos 3D, no una herramienta para inteligencia artificial ni para conectar APIs. Aunque soporta Web y WebGPU, no está diseñado para crear conectores, automatizaciones ni ejecutar modelos de IA.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
