# google-deepmind/mujoco

_Se revisaron los cambios: 2 commits, 10 archivos._

EN UNA LÍNEA: MuJoCo es un simulador de física para objetos con articulaciones y contacto entre ellos, y esta versión agrega una caché de pesos de contacto y cambios en cómo se crea el contexto de renderizado Filament.
UTILIDAD: baja

## Qué es
- MuJoCo es un programa público para simular física de cuerpos con muchas articulaciones y contacto entre piezas.
- El repositorio tiene 18.635 estrellas en GitHub.
- Incluye código para mostrar gráficos con un motor llamado Filament.
- Tiene pruebas automáticas que revisan los cálculos de contacto y rigidez.

## Qué cambió
- Se agregó la función `mj_contactJacobianBodies` para calcular el Jacobiano de contacto (una matriz usada en física) usando cuerpos y pesos ya calculados.
- Se modificó la función `mjd_flexContactStiffness` para que reciba, de forma opcional, cuerpos y pesos ya calculados y no tenga que repetir el trabajo.
- En `effContactBuild` se agregó una caché opcional en la memoria temporal del programa para guardar pesos de contacto y reusarlos en dos pasadas del cálculo.
- Se cambió la creación del contexto de renderizado `FilamentContext`: ahora hay una función `Create` que puede devolver un valor nulo si algo falla.
- La función `mjrf_createContext` ahora revisa si la configuración es nula y devuelve un valor nulo con una advertencia si no puede crear el motor de renderizado.
- Se actualizaron las pruebas y se agregó una que verifica que la caché da resultados idénticos al calcular sin caché, incluso con poca memoria.

## Cosas útiles
- Ejemplos de código en las pruebas (`test/engine/engine_metric_test.cc`, `test/render/mjrfilament_test.cc`) que se pueden copiar y reutilizar.
- La función `mj_contactJacobianBodies` para cálculos de contacto físico.
- El patrón `FilamentContext::Create`, que devuelve un valor nulo en caso de error.
- Repositorio público para descargar.

## Avisos
- Requisitos: el renderizado depende de Filament, un motor gráfico externo; este material no explica cómo instalarlo.
- Cambios en la interfaz: `mjd_flexContactStiffness` ahora recibe más parámetros; los programas antiguos que la usen deben actualizarse.
- `mjrf_createContext` puede devolver un valor nulo; quien lo use debe revisarlo antes de continuar.
- La caché de pesos usa memoria temporal y se desactiva sola si no hay suficiente espacio.
- Licencia y costos: este material no muestra la licencia ni los precios, por lo que no se puede confirmar si es gratuito para todos los usos (sin confirmar).
- Riesgos: cambiar el motor de física puede modificar el comportamiento de simulaciones ya hechas.

## ¿Sirve para sus proyectos?
No. MuJoCo es un simulador de física, no una herramienta para conectar a interfaces de programación (API) de inteligencia artificial, crear modelos propios de IA, hacer apps web ni automatizaciones generales. Solo sirve si sus proyectos necesitan simular movimiento físico, por ejemplo robots o objetos que chocan.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
