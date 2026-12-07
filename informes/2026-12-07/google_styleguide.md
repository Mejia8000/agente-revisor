# google/styleguide

_Se revisaron los cambios: 2 commits, 1 archivos._

EN UNA LÍNEA: Google actualizó su guía de estilo para el lenguaje Go con reglas y ejemplos sobre cómo escribir pruebas correctamente.
UTILIDAD: media

## Qué es
- Es el repositorio google/styleguide, que tiene 39 911 estrellas.
- Contiene guías de estilo para proyectos de código abierto de Google.
- El cambio está en el archivo go/decisions.md, que explica cómo escribir pruebas en el lenguaje Go.

## Qué cambió
Hechos:
- Se agregó que las pruebas secundarias (subtests) tienen advertencias y deben usarse solo cuando se necesita su potencia.
- Se explicó que las pruebas secundarias son comunes en pruebas basadas en tablas (una prueba con varios casos de entrada).
- Se agregó que no se debe usar una secuencia de pruebas secundarias como pasos de un mismo flujo si esos pasos no son independientes.
- Se agregó un ejemplo de código malo: usar t.Run para pasos que dependen unos de otros (por ejemplo, crear una máquina virtual, usarla y luego borrarla).
- Se agregó un ejemplo de código bueno: escribir esos pasos uno tras otro sin t.Run, con mensajes de error claros que digan qué falló y con qué datos.
- Se agregó un ejemplo de código bueno: usar t.Run cuando se necesita limpieza compartida o ejecutar pruebas en paralelo (usa t.Cleanup).
- Se cambió una recomendación: antes se decía que una secuencia de pruebas secundarias podía ser más legible; ahora se dice que suele ser mejor evitar esa estructura y usar una función auxiliar de configuración llamada desde varias pruebas separadas.
- Se agregaron enlaces internos sobre alcance de la configuración de pruebas y cómo ahorrar costos de configuración.
- Los dos cambios registrados son exportaciones automáticas desde guías internas de Google.

Suposiciones (sin confirmar):
- Que estos cambios fueron revisados por personas de Google antes de publicarse.
- Que estas reglas aplican también fuera de los proyectos de Google.

## Cosas útiles
- Ejemplos de código en Go que se pueden copiar y adaptar para escribir pruebas (casos buenos y malos).
- Explicación de cuándo usar o no usar la función t.Run en pruebas de Go.
- Enlaces a documentación oficial de Go sobre pruebas secundarias y a Bazel para filtrar pruebas.

## Avisos
- El material está en inglés; solo los nombres de código y enlaces se mantienen en inglés.
- Es una guía de estilo, no una herramienta, biblioteca ni API que se instale.
- Solo sirve si escribe código en el lenguaje Go.
- No se menciona licencia, costos ni límites en este fragmento.
- Riesgo: aplicar reglas de estilo sin entender el contexto puede hacer las pruebas más complicadas de lo necesario (sin confirmar).

## ¿Sirve para sus proyectos?
No, a menos que use el lenguaje Go. Sus proyectos (IA gratis, conectores a APIs, modelos propios, apps web y automatizaciones) no se benefician directamente de esta guía, porque no ofrece modelos, APIs ni herramientas para esos fines. Solo es útil si quiere organizar mejor las pruebas de un programa escrito en Go.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
