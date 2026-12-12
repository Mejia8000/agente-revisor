# google/styleguide

_Se revisaron los cambios: 1 commits, 1 archivos._

EN UNA LÍNEA: Google añadió una recomendación a su guía de Rust sobre cuándo conviene documentar los tiempos de vida (*lifetimes*).

UTILIDAD: Baja

## Qué es
Es un repositorio oficial de Google con reglas, recomendaciones y estándares de formato sobre cómo escribir código en diferentes lenguajes de programación.

## Qué cambió
Se modificó el archivo de la guía de Rust (`rustguide.md`) para agregar una pauta sobre comentarios de documentación:
* Normalmente no hace falta documentar los parámetros de tiempo de vida (*lifetimes*), ya que la firma del código y nombres claros son suficientes.
* Solo se deben documentar si representan condiciones especiales que el código no explica por sí solo (por ejemplo, casos como `std::thread::scope`).
* Cuando sea estrictamente necesario explicarlos, debe hacerse bajo una sección con el título `# Lifetimes`.

## Cosas útiles
* No contiene herramientas, APIs, modelos de inteligencia artificial ni código funcional para reutilizar. Solo ofrece una regla de estilo para redactar documentación en Rust.

## Avisos
* **Requisitos:** Solo tiene sentido si programas en Rust y quieres seguir las directrices internas de Google.
* **Límites:** Es un documento de texto informativo, no una biblioteca de software ni un programa ejecutable.
* **Licencia y costos:** El material de lectura es abierto y gratuito (sin confirmar los términos exactos de la licencia dentro de este fragmento).

## ¿Sirve para sus proyectos?
No. No ofrece modelos de IA, conectores de APIs, herramientas para páginas web ni funciones para automatizaciones; solo contiene una norma teórica sobre cómo escribir comentarios en Rust.
