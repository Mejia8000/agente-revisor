# google/libphonenumber

_Se revisaron los cambios: 1 commits, 3 archivos._

EN UNA LÍNEA: Google limitó la longitud máxima de texto que revisa una función de su librería de teléfonos en JavaScript.
UTILIDAD: alta

## Qué es
Hechos:
- Es una librería de Google para procesar, formatear y validar números de teléfono de otros países.
- Existe en versiones para Java, C++ y JavaScript.
- Tiene 18 401 estrellas en GitHub.

## Qué cambió
Hechos:
- En JavaScript, la función `isAlphaNumber` ahora verifica si el texto es demasiado largo y, si lo es, devuelve falso inmediatamente.
- Se agregó una prueba que comprueba que textos de más de 250 caracteres no se aceptan como números con letras.
- El registro de cambios dice que el límite es de 250 caracteres, igual que en Java y C++.

Suposiciones (sin confirmar):
- Antes de este cambio, la versión JavaScript no tenía este límite de longitud.
- El cambio evita problemas de rendimiento o errores con textos muy largos.

## Cosas útiles
- Librería gratuita de Google para validar teléfonos en aplicaciones.
- Código de ejemplo reutilizable: la función `isAlphaNumber` identifica números que contienen letras, como 1-800-FLOWERS.
- Puede usarse directamente en páginas web con JavaScript.

## Avisos
- Se necesita saber programar en JavaScript (o Java/C++) para usarla.
- El material no menciona la licencia exacta ni costos (sin confirmar).
- Solo se aplicó el límite de longitud en JavaScript; Java y C++ ya lo tenían.
- La entrada de `isAlphaNumber` en JavaScript tiene un límite de 250 caracteres.

## ¿Sirve para sus proyectos?
Sí. Sirve para apps web y automatizaciones que necesiten validar o formatear números de teléfono internacionales, y es gratuita. También puede ayudar en conectores de IA que procesen números de teléfono.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
