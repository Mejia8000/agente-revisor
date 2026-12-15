# google/styleguide

_Se revisaron los cambios: 2 commits, 1 archivos._

EN UNA LÍNEA: Actualización en la guía de C++ de Google que prohíbe usar ciertas funciones de rangos (`views`) y actualiza ejemplos de texto.

UTILIDAD: Baja

## Qué es
Es un documento que contiene las reglas y recomendaciones oficiales de Google sobre cómo escribir código en C++ (guía de estilo).

## Qué cambió
*   **Prohibición de vistas de rangos (*views*):** Se añadió una regla estricta que prohíbe usar las funciones de tipo `std::views` o `std::ranges::view` de C++20 y el uso del símbolo de tubería `|` para encadenar operaciones de datos.
*   **Motivos del cambio:** Señalan que estas funciones causan errores difíciles de ver con la memoria, empeoran el tiempo que tarda en compilar el programa y pueden generar peor rendimiento.
*   **Recomendación oficial:** Piden usar en su lugar bucles tradicionales (`for`) o algoritmos directos como `std::ranges::sort`.
*   **Actualización de texto:** Se cambiaron varios ejemplos antiguos que usaban una librería propia de Google (`absl::string_view`) para usar la opción estándar de C++ (`std::string_view`).

## Cosas útiles
*   Ejemplos de código en C++ sobre cómo filtrar o procesar listas de datos de forma tradicional y segura según el criterio de Google.
*   *Nota:* No contiene APIs, modelos de inteligencia artificial ni herramientas de software descargables; es solo documentación de texto.

## Avisos
*   **Requisitos:** Aplica solo si programas en lenguaje C++.
*   **Criterio propio:** Estas normas son decisiones internas de Google; seguirlas es opcional para proyectos externos (*sin confirmar:* otros desarrolladores fuera de Google pueden considerar útiles las funciones aquí prohibidas).
*   **Costos y licencia:** Es documentación gratuita y de código abierto.

## ¿Sirve para sus proyectos?
No. Sus proyectos son aplicaciones web, automatizaciones y conectores de inteligencia artificial. Este repositorio es únicamente un manual de reglas de estilo de programación para C++ y no ofrece herramientas, librerías ni servicios que pueda conectar o utilizar en sus sistemas.
