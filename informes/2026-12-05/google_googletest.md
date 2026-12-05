# google/googletest

_Se revisaron los cambios: 1 commits, 2 archivos._

EN UNA LÍNEA: GoogleTest mejoró su función para comprobar si una lista o colección en C++ está vacía, permitiendo usarla aunque no tenga medidor de tamaño (`size()`).
UTILIDAD: Baja

## Qué es
GoogleTest es una herramienta de código abierto para programadores de C++ que sirve para escribir y ejecutar pruebas automatizadas de software (verificar que el código funcione como se espera).

## Qué cambió
* Se modificó el verificador `IsEmpty` (que revisa si algo está vacío).
* Antes, para usar `IsEmpty`, el objeto debía tener obligatoriamente dos funciones: `empty()` (para saber si está vacío) y `size()` (para saber su tamaño).
* Ahora es más flexible: funciona si el objeto solo tiene `empty()`, si solo tiene `size()`, o si es un rango de elementos definidos por su inicio y fin (`begin()` y `end()`).
* Si no es posible medir el tamaño exacto sin consumir los datos, ahora avisa que el tamaño es desconocido ("whose size is unknown") en lugar de fallar.
* Para textos tradicionales de C (punteros a caracteres), ahora usa `std::string_view` en vez de crear una copia en `std::string`.

## Cosas útiles
* No contiene modelos de inteligencia artificial ni APIs de servicios en la nube.
* En el archivo de pruebas (`gmock-matchers-misc_test.cc`) hay ejemplos de cómo verificar listas personalizadas o flujos de datos (`std::istream_iterator`, `std::forward_list`) usando `IsEmpty()`.

## Avisos
* **Requisitos:** Requiere un entorno de desarrollo en lenguaje C++ moderno.
* **Licencia:** Es un proyecto de código abierto de Google (licencia BSD de 3 cláusulas, sin confirmar en el texto directo de este cambio).
* **Costos:** Gratuito.
* **Límites:** Este cambio solo tiene efecto si escribes pruebas unitarias en C++ usando GoogleMock/GoogleTest.

## ¿Sirve para sus proyectos?
No. Tus proyectos consisten en aplicaciones web, automatizaciones y conectores de inteligencia artificial (que típicamente usan lenguajes como Python o JavaScript). Esta actualización es una mejora técnica puntual para pruebas de software en C++ y no aporta nada para interactuar con APIs de IA ni para crear páginas web.
