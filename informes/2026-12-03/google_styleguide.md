# google/styleguide

_Se revisaron los cambios: 1 commits, 1 archivos._

EN UNA LÍNEA: Google actualizó su guía de estilo de Python para recomendar el uso de la nueva sintaxis `type` al crear alias de tipos en el código.

UTILIDAD: Baja

## Qué es
Es el repositorio de Google que contiene las guías y reglas oficiales de estilo de código para sus proyectos de código abierto.

## Qué cambió
En la guía de estilo de Python (`pyguide.md`):
* Se actualizó la regla para declarar alias de tipos (darle un nombre simplificado a tipos de datos complejos).
* Ahora se recomienda usar la palabra clave moderna `type` (por ejemplo, `type _Nombre = ...`) para código nuevo, en lugar de importar y usar `typing.TypeAlias`.
* Se explica que la nueva sintaxis no necesita importar módulos adicionales, permite parámetros de tipos directamente (como `type Matriz[T] = ...`) y se evalúa bajo demanda.
* Se añade una nota: si quieres usar un alias creado con `type` dentro de una comprobación con `isinstance()`, debes usar su propiedad `.__value__`.

## Cosas útiles
* **Ejemplos de código reutilizables:**
  Nueva sintaxis recomendada para definir tipos:
  ```python
  type _LossAndGradient = tuple[tf.Tensor, tf.Tensor]
  type ComplexMap[K] = Mapping[K, _LossAndGradient]
  ```
  Forma para acortar nombres largos de otros módulos:
  ```python
  type _ShortName = otro_modulo.NombreMuyLargo
  ```

## Avisos
* **Requisitos:** La sintaxis de declaración con la sentencia `type` solo funciona en versiones modernas de Python (Python 3.12 en adelante, *sin confirmar en el texto del commit, pero requerido por el lenguaje Python*).
* **Riesgos y límites:**
  * Si usas `isinstance(objeto, MiTipo)` con estos nuevos alias, fallará a menos que uses `isinstance(objeto, MiTipo.__value__)`.
  * La guía prohíbe explícitamente definir alias con asignaciones simples como `MiTipo = tuple[...]` porque confunde a los analizadores de código.
  * No se permite usar estos alias para esquivar las reglas de importación de Google.

## ¿Sirve para sus proyectos?
No. Es solo un documento con normas y sugerencias para escribir código limpio en Python. No contiene modelos de inteligencia artificial, conectores de APIs, librerías descargables ni código ejecutable para aplicaciones web o automatizaciones.
