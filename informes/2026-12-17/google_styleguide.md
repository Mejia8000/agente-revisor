# google/styleguide

_Se revisaron los cambios: 1 commits, 1 archivos._

EN UNA LÍNEA: Google actualizó su guía de estilo de TypeScript para explicar cuándo escribir los tipos de datos de forma explícita.
UTILIDAD: media

## Qué es
Hecho: Es una colección pública de guías de estilo de Google para proyectos de código abierto.
Hecho: Incluye una guía para el lenguaje TypeScript llamada tsguide.md.
Suposición sin confirmar: El cambio reciente proviene de guías internas de Google, porque el commit dice "Automated export from internal guides".

## Qué cambió
Hecho: Se agregó texto en tsguide.md sobre mantener los argumentos de tipo genérico escritos explícitamente a la derecha.
Hecho: Se explica que TypeScript primero intenta inferir el tipo de los argumentos que se pasan a una función o constructor, y solo después usa la anotación declarada.
Hecho: Se advierte que pasar null, una lista vacía [], un tipo más específico o valores de tipos mixtos puede hacer que TypeScript elija un tipo más estrecho o falle al elegir entre varias firmas de función.
Hecho: Se incluyen ejemplos de código marcados como "buenos" con BehaviorSubject<string|null>, BehaviorSubject<Item[]> y Map<KeyA|KeyB, string>.
Suposición sin confirmar: Estos ejemplos funcionan igual en cualquier versión de TypeScript.

## Cosas útiles
Hecho: Ejemplos de código TypeScript que se pueden copiar y reutilizar para declarar variables con tipos genéricos explícitos.
Suposición sin confirmar: Los ejemplos se pueden usar en proyectos personales sin restricciones.

## Avisos
Hecho: Es una guía de estilo, no una herramienta que se instale ni una librería.
Hecho: Los ejemplos usan BehaviorSubject (probablemente de una librería externa) y Map (de TypeScript/JavaScript), pero el material no confirma qué librerías se necesitan instalar.
Suposición sin confirmar: No hay costo por usar esta guía porque es de código abierto.
Suposición sin confirmar: No hay riesgos de seguridad al aplicar estas reglas de estilo.

## ¿Sirve para sus proyectos?
Sí. Sirve para apps web y automatizaciones escritas en TypeScript, porque ayuda a evitar errores al definir tipos de datos. No aplica si sus proyectos no usan TypeScript.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
